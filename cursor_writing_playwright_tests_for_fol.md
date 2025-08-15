# Writing playwright tests for FOLIO APIs
_Exported on 8/8/2025 at 07:42:23 GMT+10 from Cursor (1.4.2)_

---

**User**

I want to use playwright to write some tests for the FOLIO ILS APIs, mainly I think tests related to users, inventory, and circulation.

---

**Cursor**

I'm going to draft a ready-to-run Playwright API testing setup for FOLIO: config, global auth, env, and example tests for users, inventory, and circulation (checkout/checkin). I'll verify the exact FOLIO endpoints and request shapes for login, user creation, and circulation actions to ensure correctness.

I’m going to scaffold a Playwright API test suite for FOLIO (users, inventory, circulation) with env-based config, global login to Okapi, helpers, and example tests (create/read/delete user, create instance/holdings/item, checkout/checkin). I’ll assume you have an Okapi URL and admin creds; you’ll set them in `.env`.

Create these files:

- package.json
- playwright.config.ts
- src/global-setup.ts
- src/lib/okapi.ts
- tests/api/users.spec.ts
- tests/api/inventory.spec.ts
- tests/api/circulation.spec.ts
- .env.example
- .gitignore
- README.md

Below are the contents.

```json
{
  "name": "folio-api-tests",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "test": "playwright test",
    "test:headed": "playwright test --headed",
    "test:ui": "playwright test --ui"
  },
  "devDependencies": {
    "@playwright/test": "^1.45.0",
    "@types/node": "^20.12.7",
    "typescript": "^5.4.5"
  },
  "dependencies": {
    "dotenv": "^16.4.5",
    "uuid": "^9.0.1"
  }
}
```

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import * as dotenv from 'dotenv';

dotenv.config();

export default defineConfig({
  testDir: './tests',
  timeout: 60_000,
  fullyParallel: false,
  reporter: [['list'], ['html', { outputFolder: 'playwright-report', open: 'never' }]],
  globalSetup: './src/global-setup.ts',
});
```

```ts
// src/global-setup.ts
import { request } from '@playwright/test';
import * as dotenv from 'dotenv';

dotenv.config();

function parseCookie(header: string | undefined, name: string): string | undefined {
  if (!header) return undefined;
  const parts = header.split(/,\s*(?=[^;]+=)/); // split multiple Set-Cookie headers coalesced
  for (const p of parts) {
    const m = p.match(new RegExp(`${name}=([^;]+)`));
    if (m) return m[1];
  }
  return undefined;
}

export default async function globalSetup() {
  const okapiUrl = process.env.FOLIO_OKAPI_URL;
  const tenant = process.env.FOLIO_TENANT;
  const username = process.env.FOLIO_USERNAME;
  const password = process.env.FOLIO_PASSWORD;
  const insecure = process.env.FOLIO_INSECURE_TLS === '1';

  if (!okapiUrl || !tenant || !username || !password) {
    throw new Error('Missing FOLIO_OKAPI_URL, FOLIO_TENANT, FOLIO_USERNAME or FOLIO_PASSWORD env.');
  }

  const api = await request.newContext({
    baseURL: okapiUrl,
    ignoreHTTPSErrors: insecure,
    extraHTTPHeaders: {
      'content-type': 'application/json',
      'accept': 'application/json',
      'x-okapi-tenant': tenant,
    },
  });

  // Try legacy /authn/login first (x-okapi-token header), then login-with-expiry fallbacks.
  let token: string | undefined;

  // 1) Legacy
  try {
    const res = await api.post('/authn/login', {
      data: { username, password },
      headers: { accept: 'text/plain' },
    });
    if (res.ok()) {
      token = res.headers()['x-okapi-token'];
    }
  } catch {
    // ignore
  }

  // 2) Modern (via bl-users) – token in folioAccessToken cookie
  if (!token) {
    try {
      const res = await api.post('/bl-users/login-with-expiry', {
        data: { username, password },
      });
      if (res.ok()) {
        const setCookie = res.headers()['set-cookie'];
        token = parseCookie(setCookie, 'folioAccessToken');
      }
    } catch {
      // ignore
    }
  }

  // 3) Modern (direct /authn/login-with-expiry)
  if (!token) {
    try {
      const res = await api.post('/authn/login-with-expiry', {
        data: { username, password },
      });
      if (res.ok()) {
        const setCookie = res.headers()['set-cookie'];
        token = parseCookie(setCookie, 'folioAccessToken');
      }
    } catch {
      // ignore
    }
  }

  if (!token) {
    throw new Error('Failed to obtain Okapi access token.');
  }

  // Make token available to tests
  process.env.FOLIO_OKAPI_TOKEN = token;

  await api.dispose();
}
```

```ts
// src/lib/okapi.ts
import * as dotenv from 'dotenv';
dotenv.config();

export function okapiBaseURL(): string {
  const url = process.env.FOLIO_OKAPI_URL;
  if (!url) throw new Error('FOLIO_OKAPI_URL is not set');
  return url;
}

export function okapiHeaders(): Record<string, string> {
  const tenant = process.env.FOLIO_TENANT;
  const token = process.env.FOLIO_OKAPI_TOKEN;
  if (!tenant || !token) throw new Error('Missing tenant or token. Did global setup run?');
  return {
    'accept': 'application/json',
    'content-type': 'application/json',
    'x-okapi-tenant': tenant,
    'x-okapi-token': token,
  };
}

export function insecureTLS(): boolean {
  return process.env.FOLIO_INSECURE_TLS === '1';
}
```

```ts
// tests/api/users.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

test('users: create, read, delete', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve a patron group to satisfy required field
  const groupsRes = await api.get('/groups?limit=1');
  expect(groupsRes.ok()).toBeTruthy();
  const groupsJson = await groupsRes.json();
  const patronGroupId = groupsJson.usergroups?.[0]?.id;
  expect(patronGroupId).toBeTruthy();

  const userId = uuidv4();
  const barcode = `u-${Date.now()}`;
  const username = `apitest_${userId.slice(0, 8)}`;

  // Create user
  const createRes = await api.post('/users', {
    data: {
      id: userId,
      username,
      barcode,
      active: true,
      personal: { lastName: 'API', firstName: 'Test' },
      patronGroup: patronGroupId,
    },
  });
  expect(createRes.status()).toBe(201);

  // Read user
  const getRes = await api.get(`/users/${userId}`);
  expect(getRes.ok()).toBeTruthy();
  const userJson = await getRes.json();
  expect(userJson.username).toBe(username);
  expect(userJson.barcode).toBe(barcode);

  // Cleanup
  const delRes = await api.delete(`/users/${userId}`);
  expect([204, 200]).toContain(delRes.status());

  await api.dispose();
});
```

```ts
// tests/api/inventory.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

async function firstId(api: any, path: string, arrayKey: string): Promise<string> {
  const res = await api.get(`${path}?limit=1`);
  if (!res.ok()) throw new Error(`Failed GET ${path}`);
  const j = await res.json();
  const arr = j[arrayKey];
  if (!arr?.length) throw new Error(`No records at ${path}`);
  return arr[0].id;
}

test('inventory: create instance, holdings, item, then delete all', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve reference data
  const instanceTypeId = await firstId(api, '/instance-types', 'instanceTypes');
  const locationId = await firstId(api, '/locations', 'locations');
  const holdingsTypeId = await firstId(api, '/holdings-types', 'holdingsTypes');
  const materialTypeId = await firstId(api, '/material-types', 'mtypes');
  const loanTypeId = await firstId(api, '/loan-types', 'loantypes');

  // Create instance (business API)
  const instanceId = uuidv4();
  const instRes = await api.post('/inventory/instances', {
    data: {
      id: instanceId,
      title: `API Instance ${instanceId.slice(0, 8)}`,
      instanceTypeId,
    },
  });
  expect(instRes.status()).toBe(201);

  // Create holdings (storage API to minimize business rules)
  const holdingsId = uuidv4();
  const holdRes = await api.post('/holdings-storage/holdings', {
    data: {
      id: holdingsId,
      instanceId,
      holdingsTypeId,
      permanentLocationId: locationId,
    },
  });
  expect(holdRes.status()).toBe(201);

  // Create item (storage API)
  const itemId = uuidv4();
  const barcode = `it-${Date.now()}`;
  const itemRes = await api.post('/item-storage/items', {
    data: {
      id: itemId,
      holdingsRecordId: holdingsId,
      barcode,
      status: { name: 'Available' },
      materialTypeId,
      permanentLoanTypeId: loanTypeId,
    },
  });
  expect(itemRes.status()).toBe(201);

  // Verify item can be fetched
  const getItemRes = await api.get(`/item-storage/items/${itemId}`);
  expect(getItemRes.ok()).toBeTruthy();

  // Cleanup: delete item, holdings, instance
  expect((await api.delete(`/item-storage/items/${itemId}`)).status()).toBe(204);
  expect((await api.delete(`/holdings-storage/holdings/${holdingsId}`)).status()).toBe(204);
  // Business delete for instance
  expect((await api.delete(`/inventory/instances/${instanceId}`)).status()).toBe(204);

  await api.dispose();
});
```

```ts
// tests/api/circulation.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

async function firstId(api: any, path: string, arrayKey: string): Promise<string> {
  const res = await api.get(`${path}?limit=1`);
  if (!res.ok()) throw new Error(`Failed GET ${path}`);
  const j = await res.json();
  const arr = j[arrayKey];
  if (!arr?.length) throw new Error(`No records at ${path}`);
  return arr[0].id;
}

test('circulation: checkout by barcode then checkin', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve reference data
  const patronGroupId = await firstId(api, '/groups', 'usergroups');
  const instanceTypeId = await firstId(api, '/instance-types', 'instanceTypes');
  const locationId = await firstId(api, '/locations', 'locations');
  const holdingsTypeId = await firstId(api, '/holdings-types', 'holdingsTypes');
  const materialTypeId = await firstId(api, '/material-types', 'mtypes');
  const loanTypeId = await firstId(api, '/loan-types', 'loantypes');
  const servicePointId = await firstId(api, '/service-points', 'servicepoints');

  // Create user with barcode
  const userId = uuidv4();
  const userBarcode = `ub-${Date.now()}`;
  const username = `circ_${userId.slice(0, 8)}`;
  expect((await api.post('/users', {
    data: {
      id: userId,
      username,
      barcode: userBarcode,
      active: true,
      personal: { lastName: 'Circ', firstName: 'Patron' },
      patronGroup: patronGroupId,
    },
  })).status()).toBe(201);

  // Create instance/holdings/item with barcode
  const instanceId = uuidv4();
  expect((await api.post('/inventory/instances', {
    data: { id: instanceId, title: `Circ Inst ${instanceId.slice(0, 8)}`, instanceTypeId },
  })).status()).toBe(201);

  const holdingsId = uuidv4();
  expect((await api.post('/holdings-storage/holdings', {
    data: { id: holdingsId, instanceId, holdingsTypeId, permanentLocationId: locationId },
  })).status()).toBe(201);

  const itemId = uuidv4();
  const itemBarcode = `ib-${Date.now()}`;
  expect((await api.post('/item-storage/items', {
    data: {
      id: itemId,
      holdingsRecordId: holdingsId,
      barcode: itemBarcode,
      status: { name: 'Available' },
      materialTypeId,
      permanentLoanTypeId: loanTypeId,
    },
  })).status()).toBe(201);

  // Checkout by barcode
  const coRes = await api.post('/circulation/check-out-by-barcode', {
    data: { itemBarcode, userBarcode, servicePointId },
  });
  expect(coRes.ok()).toBeTruthy();
  const loan = await coRes.json();
  expect(loan.item?.barcode ?? loan.item?.barcode).toBe(itemBarcode);

  // Checkin by barcode
  const ciRes = await api.post('/circulation/check-in-by-barcode', {
    data: { itemBarcode, servicePointId },
  });
  expect(ciRes.ok()).toBeTruthy();

  // Cleanup
  expect((await api.delete(`/item-storage/items/${itemId}`)).status()).toBe(204);
  expect((await api.delete(`/holdings-storage/holdings/${holdingsId}`)).status()).toBe(204);
  expect((await api.delete(`/inventory/instances/${instanceId}`)).status()).toBe(204);
  expect((await api.delete(`/users/${userId}`)).status()).toBe(204);

  await api.dispose();
});
```

```
# .env.example
FOLIO_OKAPI_URL=https://folio-snapshot-okapi.dev.folio.org
FOLIO_TENANT=diku
FOLIO_USERNAME=diku_admin
FOLIO_PASSWORD=admin

# set to 1 to ignore TLS issues (self-signed etc.)
FOLIO_INSECURE_TLS=0
```

```
# .gitignore
node_modules/
test-results/
playwright-report/
.playwright/
.auth/
.env
```

```md
### README.md

Prereqs:
- Node 18+
- Okapi base URL, tenant, and admin credentials.

Setup:
1) Copy `.env.example` to `.env` and fill values.
2) Install deps:
   - npm i
   - npx playwright install

Run:
- npm test

Notes:
- Global setup logs in against Okapi using `/authn/login` or `login-with-expiry`, exporting the token as `FOLIO_OKAPI_TOKEN` for test runs.
- Tests use storage-level endpoints for holdings/items to minimize business constraints.
- Set `FOLIO_INSECURE_TLS=1` if your Okapi uses self-signed TLS.
```

Status update:
- Added Playwright config, global Okapi auth (supports legacy header and modern cookie login), helpers, and three API suites covering users, inventory (instance/holdings/item), and circulation (checkout/checkin). All tests clean up created data.

- Ensure `.env` is set, then run `npm i` and `npx playwright install`, followed by `npm test`.

- If you prefer using existing barcodes or service points, we can switch the circulation test to rely on env values instead of creating records.

```json
{
  "name": "folio-api-tests",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "test": "playwright test",
    "test:headed": "playwright test --headed",
    "test:ui": "playwright test --ui"
  },
  "devDependencies": {
    "@playwright/test": "^1.45.0",
    "@types/node": "^20.12.7",
    "typescript": "^5.4.5"
  },
  "dependencies": {
    "dotenv": "^16.4.5",
    "uuid": "^9.0.1"
  }
}
```

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import * as dotenv from 'dotenv';

dotenv.config();

export default defineConfig({
  testDir: './tests',
  timeout: 60_000,
  fullyParallel: false,
  reporter: [['list'], ['html', { outputFolder: 'playwright-report', open: 'never' }]],
  globalSetup: './src/global-setup.ts',
});
```

```typescript
// src/global-setup.ts
import { request } from '@playwright/test';
import * as dotenv from 'dotenv';

dotenv.config();

function parseCookie(header: string | undefined, name: string): string | undefined {
  if (!header) return undefined;
  const parts = header.split(/,\s*(?=[^;]+=)/); // split multiple Set-Cookie headers coalesced
  for (const p of parts) {
    const m = p.match(new RegExp(`${name}=([^;]+)`));
    if (m) return m[1];
  }
  return undefined;
}

export default async function globalSetup() {
  const okapiUrl = process.env.FOLIO_OKAPI_URL;
  const tenant = process.env.FOLIO_TENANT;
  const username = process.env.FOLIO_USERNAME;
  const password = process.env.FOLIO_PASSWORD;
  const insecure = process.env.FOLIO_INSECURE_TLS === '1';

  if (!okapiUrl || !tenant || !username || !password) {
    throw new Error('Missing FOLIO_OKAPI_URL, FOLIO_TENANT, FOLIO_USERNAME or FOLIO_PASSWORD env.');
  }

  const api = await request.newContext({
    baseURL: okapiUrl,
    ignoreHTTPSErrors: insecure,
    extraHTTPHeaders: {
      'content-type': 'application/json',
      'accept': 'application/json',
      'x-okapi-tenant': tenant,
    },
  });

  // Try legacy /authn/login first (x-okapi-token header), then login-with-expiry fallbacks.
  let token: string | undefined;

  // 1) Legacy
  try {
    const res = await api.post('/authn/login', {
      data: { username, password },
      headers: { accept: 'text/plain' },
    });
    if (res.ok()) {
      token = res.headers()['x-okapi-token'];
    }
  } catch {
    // ignore
  }

  // 2) Modern (via bl-users) – token in folioAccessToken cookie
  if (!token) {
    try {
      const res = await api.post('/bl-users/login-with-expiry', {
        data: { username, password },
      });
      if (res.ok()) {
        const setCookie = res.headers()['set-cookie'];
        token = parseCookie(setCookie, 'folioAccessToken');
      }
    } catch {
      // ignore
    }
  }

  // 3) Modern (direct /authn/login-with-expiry)
  if (!token) {
    try {
      const res = await api.post('/authn/login-with-expiry', {
        data: { username, password },
      });
      if (res.ok()) {
        const setCookie = res.headers()['set-cookie'];
        token = parseCookie(setCookie, 'folioAccessToken');
      }
    } catch {
      // ignore
    }
  }

  if (!token) {
    throw new Error('Failed to obtain Okapi access token.');
  }

  // Make token available to tests
  process.env.FOLIO_OKAPI_TOKEN = token;

  await api.dispose();
}
```

```typescript
// src/lib/okapi.ts
import * as dotenv from 'dotenv';
dotenv.config();

export function okapiBaseURL(): string {
  const url = process.env.FOLIO_OKAPI_URL;
  if (!url) throw new Error('FOLIO_OKAPI_URL is not set');
  return url;
}

export function okapiHeaders(): Record<string, string> {
  const tenant = process.env.FOLIO_TENANT;
  const token = process.env.FOLIO_OKAPI_TOKEN;
  if (!tenant || !token) throw new Error('Missing tenant or token. Did global setup run?');
  return {
    'accept': 'application/json',
    'content-type': 'application/json',
    'x-okapi-tenant': tenant,
    'x-okapi-token': token,
  };
}

export function insecureTLS(): boolean {
  return process.env.FOLIO_INSECURE_TLS === '1';
}
```

```typescript
// tests/api/users.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

test('users: create, read, delete', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve a patron group to satisfy required field
  const groupsRes = await api.get('/groups?limit=1');
  expect(groupsRes.ok()).toBeTruthy();
  const groupsJson = await groupsRes.json();
  const patronGroupId = groupsJson.usergroups?.[0]?.id;
  expect(patronGroupId).toBeTruthy();

  const userId = uuidv4();
  const barcode = `u-${Date.now()}`;
  const username = `apitest_${userId.slice(0, 8)}`;

  // Create user
  const createRes = await api.post('/users', {
    data: {
      id: userId,
      username,
      barcode,
      active: true,
      personal: { lastName: 'API', firstName: 'Test' },
      patronGroup: patronGroupId,
    },
  });
  expect(createRes.status()).toBe(201);

  // Read user
  const getRes = await api.get(`/users/${userId}`);
  expect(getRes.ok()).toBeTruthy();
  const userJson = await getRes.json();
  expect(userJson.username).toBe(username);
  expect(userJson.barcode).toBe(barcode);

  // Cleanup
  const delRes = await api.delete(`/users/${userId}`);
  expect([204, 200]).toContain(delRes.status());

  await api.dispose();
});
```

```typescript
// tests/api/inventory.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

async function firstId(api: any, path: string, arrayKey: string): Promise<string> {
  const res = await api.get(`${path}?limit=1`);
  if (!res.ok()) throw new Error(`Failed GET ${path}`);
  const j = await res.json();
  const arr = j[arrayKey];
  if (!arr?.length) throw new Error(`No records at ${path}`);
  return arr[0].id;
}

test('inventory: create instance, holdings, item, then delete all', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve reference data
  const instanceTypeId = await firstId(api, '/instance-types', 'instanceTypes');
  const locationId = await firstId(api, '/locations', 'locations');
  const holdingsTypeId = await firstId(api, '/holdings-types', 'holdingsTypes');
  const materialTypeId = await firstId(api, '/material-types', 'mtypes');
  const loanTypeId = await firstId(api, '/loan-types', 'loantypes');

  // Create instance (business API)
  const instanceId = uuidv4();
  const instRes = await api.post('/inventory/instances', {
    data: {
      id: instanceId,
      title: `API Instance ${instanceId.slice(0, 8)}`,
      instanceTypeId,
    },
  });
  expect(instRes.status()).toBe(201);

  // Create holdings (storage API to minimize business rules)
  const holdingsId = uuidv4();
  const holdRes = await api.post('/holdings-storage/holdings', {
    data: {
      id: holdingsId,
      instanceId,
      holdingsTypeId,
      permanentLocationId: locationId,
    },
  });
  expect(holdRes.status()).toBe(201);

  // Create item (storage API)
  const itemId = uuidv4();
  const barcode = `it-${Date.now()}`;
  const itemRes = await api.post('/item-storage/items', {
    data: {
      id: itemId,
      holdingsRecordId: holdingsId,
      barcode,
      status: { name: 'Available' },
      materialTypeId,
      permanentLoanTypeId: loanTypeId,
    },
  });
  expect(itemRes.status()).toBe(201);

  // Verify item can be fetched
  const getItemRes = await api.get(`/item-storage/items/${itemId}`);
  expect(getItemRes.ok()).toBeTruthy();

  // Cleanup: delete item, holdings, instance
  expect((await api.delete(`/item-storage/items/${itemId}`)).status()).toBe(204);
  expect((await api.delete(`/holdings-storage/holdings/${holdingsId}`)).status()).toBe(204);
  // Business delete for instance
  expect((await api.delete(`/inventory/instances/${instanceId}`)).status()).toBe(204);

  await api.dispose();
});
```

```typescript
// tests/api/circulation.spec.ts
import { test, expect, request } from '@playwright/test';
import { v4 as uuidv4 } from 'uuid';
import { okapiBaseURL, okapiHeaders, insecureTLS } from '../../src/lib/okapi';

async function firstId(api: any, path: string, arrayKey: string): Promise<string> {
  const res = await api.get(`${path}?limit=1`);
  if (!res.ok()) throw new Error(`Failed GET ${path}`);
  const j = await res.json();
  const arr = j[arrayKey];
  if (!arr?.length) throw new Error(`No records at ${path}`);
  return arr[0].id;
}

test('circulation: checkout by barcode then checkin', async () => {
  const api = await request.newContext({
    baseURL: okapiBaseURL(),
    ignoreHTTPSErrors: insecureTLS(),
    extraHTTPHeaders: okapiHeaders(),
  });

  // Resolve reference data
  const patronGroupId = await firstId(api, '/groups', 'usergroups');
  const instanceTypeId = await firstId(api, '/instance-types', 'instanceTypes');
  const locationId = await firstId(api, '/locations', 'locations');
  const holdingsTypeId = await firstId(api, '/holdings-types', 'holdingsTypes');
  const materialTypeId = await firstId(api, '/material-types', 'mtypes');
  const loanTypeId = await firstId(api, '/loan-types', 'loantypes');
  const servicePointId = await firstId(api, '/service-points', 'servicepoints');

  // Create user with barcode
  const userId = uuidv4();
  const userBarcode = `ub-${Date.now()}`;
  const username = `circ_${userId.slice(0, 8)}`;
  expect((await api.post('/users', {
    data: {
      id: userId,
      username,
      barcode: userBarcode,
      active: true,
      personal: { lastName: 'Circ', firstName: 'Patron' },
      patronGroup: patronGroupId,
    },
  })).status()).toBe(201);

  // Create instance/holdings/item with barcode
  const instanceId = uuidv4();
  expect((await api.post('/inventory/instances', {
    data: { id: instanceId, title: `Circ Inst ${instanceId.slice(0, 8)}`, instanceTypeId },
  })).status()).toBe(201);

  const holdingsId = uuidv4();
  expect((await api.post('/holdings-storage/holdings', {
    data: { id: holdingsId, instanceId, holdingsTypeId, permanentLocationId: locationId },
  })).status()).toBe(201);

  const itemId = uuidv4();
  const itemBarcode = `ib-${Date.now()}`;
  expect((await api.post('/item-storage/items', {
    data: {
      id: itemId,
      holdingsRecordId: holdingsId,
      barcode: itemBarcode,
      status: { name: 'Available' },
      materialTypeId,
      permanentLoanTypeId: loanTypeId,
    },
  })).status()).toBe(201);

  // Checkout by barcode
  const coRes = await api.post('/circulation/check-out-by-barcode', {
    data: { itemBarcode, userBarcode, servicePointId },
  });
  expect(coRes.ok()).toBeTruthy();
  const loan = await coRes.json();
  expect(loan.item?.barcode ?? loan.item?.barcode).toBe(itemBarcode);

  // Checkin by barcode
  const ciRes = await api.post('/circulation/check-in-by-barcode', {
    data: { itemBarcode, servicePointId },
  });
  expect(ciRes.ok()).toBeTruthy();

  // Cleanup
  expect((await api.delete(`/item-storage/items/${itemId}`)).status()).toBe(204);
  expect((await api.delete(`/holdings-storage/holdings/${holdingsId}`)).status()).toBe(204);
  expect((await api.delete(`/inventory/instances/${instanceId}`)).status()).toBe(204);
  expect((await api.delete(`/users/${userId}`)).status()).toBe(204);

  await api.dispose();
});
```

```plaintext
# .env.example
FOLIO_OKAPI_URL=https://folio-snapshot-okapi.dev.folio.org
FOLIO_TENANT=diku
FOLIO_USERNAME=diku_admin
FOLIO_PASSWORD=admin

# set to 1 to ignore TLS issues (self-signed etc.)
FOLIO_INSECURE_TLS=0
```

```plaintext
# .gitignore
node_modules/
test-results/
playwright-report/
.playwright/
.auth/
.env
```

```plaintext
### README.md

Prereqs:
- Node 18+
- Okapi base URL, tenant, and admin credentials.

Setup:
1) Copy `.env.example` to `.env` and fill values.
2) Install deps:
   - npm i
   - npx playwright install

Run:
- npm test

Notes:
- Global setup logs in against Okapi using `/authn/login` or `login-with-expiry`, exporting the token as `FOLIO_OKAPI_TOKEN` for test runs.
- Tests use storage-level endpoints for holdings/items to minimize business constraints.
- Set `FOLIO_INSECURE_TLS=1` if your Okapi uses self-signed TLS.
```

