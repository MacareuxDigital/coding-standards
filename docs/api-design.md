# API Design

This page covers HTTP and JSON APIs built for our projects, whether used by our own front ends, mobile apps, or third parties.

**Compatibility rule:** Existing APIs keep their current contract. The conventions below apply to new APIs and to new endpoints added to existing APIs. Changing an existing endpoint must follow section 10 and must not break current clients without a planned version change.

## 1. Scope

- **Must** check the existing contract before adding an endpoint. Follow the naming, response shape, and error format the API already uses.
- **Should** use these conventions for new APIs. Where the existing API differs, the existing contract wins and the difference is noted in the API documentation.

## 2. URLs and naming

- **Should** use plural nouns for resources: `/invoices`, `/invoices/{id}`.
- **Should** keep nesting to one level: `/projects/{id}/invoices`. Use a top-level path when the resource can be reached directly.
- **Should** use a verb only for an action that is not a plain create, update, or delete, and attach it to the resource: `POST /invoices/{id}/cancel`.
- **Should** use lowercase and hyphens for path segments: `/payment-methods`.
- **Should** put the version first: `/api/v1/invoices`.
- **Should** use query parameters for filtering, sorting, and pagination: `?status=paid&sort=-createdAt`.

## 3. HTTP methods

| Method | Use | Safe | Idempotent |
| --- | --- | --- | --- |
| `GET` | Read a resource or a list | Yes | Yes |
| `POST` | Create a resource, or run an action | No | No |
| `PUT` | Replace a resource with the full representation | No | Yes |
| `PATCH` | Change some fields of a resource | No | Usually |
| `DELETE` | Delete a resource | No | Yes |

- **Must not** change data with `GET`.
- **Should** document whether `PATCH` uses a full merge or a JSON Patch document, and keep it consistent across the API.

## 4. Status codes

| Code | When to use |
| --- | --- |
| `200 OK` | Successful read or update that returns the resource |
| `201 Created` | A resource was created. Return a `Location` header |
| `204 No Content` | Success with no response body, such as a delete |
| `400 Bad Request` | The request is malformed (invalid JSON, wrong content type) |
| `401 Unauthorized` | The client is not authenticated |
| `403 Forbidden` | The client is authenticated but not allowed to do this |
| `404 Not Found` | The resource does not exist, or the client must not know that it exists |
| `409 Conflict` | The request conflicts with the current state, such as a duplicate or a stale update |
| `422 Unprocessable Content` | The JSON is valid, but a field fails validation |
| `429 Too Many Requests` | Rate limit reached. Return `Retry-After` |
| `500 Internal Server Error` | Unexpected failure. Never expose stack traces |

- **Should** use `422` for field validation errors. If the existing API uses `400` for these, keep `400`.
- **Must** return the same status for the same kind of failure everywhere in the API.

## 5. Response structure

Recommended shape for new APIs:

```json
{
  "data": {
    "id": "inv_1001",
    "number": "INV-2026-0001",
    "status": "paid",
    "dueDate": "2026-12-31",
    "createdAt": "2026-11-30T10:15:00Z"
  }
}
```

List responses include paging metadata:

```json
{
  "data": [{ "id": "inv_1001", "number": "INV-2026-0001" }],
  "meta": { "nextCursor": "eyJpZCI6MTAwMX0" }
}
```

- **Should** use camelCase for JSON properties in new APIs. Keep snake_case if the existing contract uses it.
- **Should** use ISO 8601 dates. Use UTC timestamps with `Z`, and dates without time for date-only values.
- **Should** return IDs as strings, even when the database uses integers. This avoids precision and type surprises in clients.
- **Must not** return fields that the caller is not authorized to see.

## 6. Errors

Recommended error shape:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid.",
    "details": [
      { "field": "dueDate", "message": "Due date must be after the issue date." }
    ]
  }
}
```

- **Should** use a stable machine-readable `code` that clients can branch on. The `message` is for people and may change.
- **Must not** return stack traces, SQL errors, file paths, or internal class names.
- **Should** log the internal detail with a request ID and return that ID to the client for support.

## 7. Validation

- **Must** validate every input on the server, including IDs, types, lengths, ranges, and allowed values.
- **Must** reject unknown fields in write requests, or document that they are ignored.
- **Should** reuse the project's validation classes or Concrete's validation services instead of new ad-hoc checks.
- **Should** return all field errors in one response, not one at a time.

## 8. Authentication and authorization

- **Must** use HTTPS for every API endpoint.
- **Must** check authorization on the server for each request, including object-level checks. A valid login does not allow access to any record (see [Security, section 2](security.md#2-authentication-and-authorization)).
- **Should** use the Concrete session for APIs called by the same site's JavaScript. Use token-based authentication (for example, a bearer token in the `Authorization` header) for other clients.
- **Must** apply CSRF protection to cookie-authenticated APIs that change data (see [Security, section 5](security.md#5-csrf-protection)).
- **Must not** put tokens, API keys, or passwords in URLs or query strings. They appear in logs and browser history.
- **Should** rate-limit authentication endpoints and public endpoints.
- **Should** restrict CORS to the origins that need access. Do not use `*` with credentials.

## 9. Pagination

- **Should** paginate every list endpoint. Set a default page size and a maximum.
- **Should** use cursor pagination for large or frequently changing data. Offset pagination is acceptable for small, stable lists.
- **Should** return the total count only when it is cheap to calculate.
- **Must** document the sort order, because pagination is meaningless without a stable order.

## 10. Versioning and breaking changes

A change is **breaking** if it:

- removes or renames a field, endpoint, or query parameter;
- changes the type or meaning of a field;
- makes an optional input required;
- changes the status code or error code for an existing case;
- changes the default sort order or pagination behavior that clients depend on.

Adding an optional field, a new endpoint, or a new optional query parameter is not breaking. Clients should ignore fields they do not know.

- **Must not** ship a breaking change to an existing API without a planned version change and team agreement.
- **Should** deprecate before removal: document the change, add a `Sunset` header with the date ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)), and announce it in the [CHANGELOG](documentation-standards.md#2-changelog).
- **Should** keep the old version available for a period the team agrees with the client.

## 11. Documentation

- **Must** document every new endpoint in the same pull request, using OpenAPI for new APIs (see [Documentation Guidelines](documentation-standards.md#4-api-documentation)).
- **Should** include one request and one response example for each endpoint, using fake data.
- **Should** document the error codes an endpoint can return.

## Related pages

- [Security](security.md)
- [Testing and QA](testing-qa.md)
- [Documentation Guidelines](documentation-standards.md)
