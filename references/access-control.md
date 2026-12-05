# Access control: user, permissions and context (Angular)

## Single source
`AccessControlService` (`src/app/@shared/services/access-control.service.ts`) owns everything the signed-in user carries: the user record, employee, role, entity, financial year, and the menu permission tree loaded at login.

## Rule
Components, services, guards and templates read the user, the context and the permissions **only** through `AccessControlService`.

- Do not read `localStorage` or `sessionStorage` for these values.
- Do not copy the storage keys into new code.
- Exception: the auth layer (`@auth/`) that writes the session.

Current state (recorded 2026-12-05, not yet migrated): 81 files inject the service, but about 2,200 direct reads of its storage keys remain in about 905 files outside it. New and changed code must use the service. Migrating the rest is a planned change, not part of ordinary feature work.

## API

### User and context
| Member | Returns |
|---|---|
| `getUser()` | the signed-in user record, or `null` |
| `getEmployeeId()` | number; `-1` when missing |
| `getRoleId()` | number; `-1` when missing |
| `getEntityId()` | number; `-1` when missing |
| `getFinancialId()` | number; `-1` when missing |
| `getRoleName()`, `getRoleCode()` | string; `''` when missing |
| `getUserContext()` | `{ employeeId, roleId, entityId, financialId }` in one call |

Treat `-1` as "missing" and do not send it to the API.

### Permissions
| Member | Use |
|---|---|
| `canRead(path)` | a screen or menu item, by menu path such as `'configurational-master/state-master'` |
| `canWrite(path)` | create and edit actions |
| `canDelete(path)` | delete actions |
| `hasPermission(moduleId, 'read' \| 'write' \| 'remove')` | when the numeric module id is known |
| `hasModuleAccess(moduleId)` | the module is visible |
| `hasReadWriteRemoveAccess(moduleId)` | the full access object, or `null` |
| `getCurrentAccessData()` | the whole snapshot, or `null` |
| `accessData$()` | an observable, for screens that must react to a change |

`canRead` always returns true for `'ess/dashboard'`. An unknown path returns `false`.

### Lifecycle (auth layer only)
`initializeAccess(employeeId, roleId, entityId)`, `refreshAccess()`, `clearAccess()`.

## How to use it
1. **The UI check does not replace the server check.** The API must still authorise every request (see `api-standard.md`). The UI check only shows, hides or disables.
2. **Pick the right check.** `canWrite` for create, edit and add-new. `canDelete` for delete. `canRead` for a screen or menu. `hasPermission` when you only have the module id.
3. **Take user context from `getUserContext()`** instead of making separate calls.
4. **In templates, bind a getter**, for example `get canCreate(): boolean`, not a method that does work on every change detection.
5. **Read once, or subscribe.** Read in the constructor or `ngOnInit` for stable values. Subscribe to `accessData$()` only when a screen must react to a change of role or entity.
6. **Do not cache permissions** in fields that outlive the session.
7. **Handle the missing-value case.** Check `-1` or `null` before using a value.
8. **Path strings are silent.** A typo in a path returns `false` without an error. Compare it with the menu tree from `getCurrentAccessData()`.

```ts
constructor(private access: AccessControlService) {}

get canCreate(): boolean {
  return this.access.canWrite('purchase/purchase-request');
}
```

```html
<app-button *ngIf="canCreate" variant="primary" icon="add" (clicked)="create()">New PR</app-button>
```

## Review checklist
- [ ] No `localStorage` or `sessionStorage` read for user, context or permission values outside `@auth/`
- [ ] Permission checks use `canRead`, `canWrite`, `canDelete` or `hasPermission`
- [ ] The server still authorises the action
- [ ] Missing values (`-1`, `null`) are handled
- [ ] Specs provide a mock `AccessControlService` (see Testing below)

## Testing
Provide a stub instead of the real service:
```ts
{ provide: AccessControlService, useValue: { canWrite: () => true, canRead: () => true, canDelete: () => false, getUserContext: () => ({ employeeId: 1, roleId: 1, entityId: 1, financialId: 1 }) } }
```
