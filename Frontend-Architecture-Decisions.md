## Routing
We decided not to use the route.ts functionality of Next.js.

**Reasons:**
* We already handle all auth logic in the backend
* The frontend acts only as a client

Instead, we use service modules. Each frontend “service” corresponds to a backend controller:
* taskservice.ts
* deletedTaskService.ts
* adminService.ts

**Benefits:**
* Centralized API logic
* Cleaner frontend code and architecture
* Easier error handling
* Easy refactoring if endpoints change