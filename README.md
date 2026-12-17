# RevWorkForce HRMS

**One HR portal for employees, managers and administrators.** Employees submit leave and expenses, managers review requests, and administrators maintain the records and policies behind those decisions.

**Angular 21 · TypeScript · Java 17 · Spring Boot · MySQL**

## Follow a leave request

| Step | API | What to inspect |
| --- | --- | --- |
| Check entitlement | `GET /api/employees/leaves/balance` | [Employee leave controller](RevWorkforce/src/main/java/org/example/workforce/controller/EmployeeLeaveController.java) |
| Submit dates | `POST /api/employees/leaves/apply` | [Leave rules and persistence](RevWorkforce/src/main/java/org/example/workforce/service/LeaveService.java) |
| Review the team queue | `GET /api/manager/leaves/team` | [Manager leave controller](RevWorkforce/src/main/java/org/example/workforce/controller/ManagerLeaveController.java) |
| Record a decision | `PATCH /api/manager/leaves/{leaveId}/action` | [Manager controller tests](RevWorkforce/src/test/java/org/example/workforce/controller/ManagerLeaveControllerTest.java) |

For a walkthrough, use separate employee and manager test accounts. Apply for leave, review the request in the manager queue and check the resulting status in the employee view.

## How the portal fits together

The [Angular client](RevWorkForce-Frontend) calls a [single Spring Boot application](RevWorkforce). The [development proxy](RevWorkForce-Frontend/proxy.conf.json) forwards `/api` and `/ws` to port `8080`. The backend handles [access rules](RevWorkforce/src/main/java/org/example/workforce/config/SecurityConfig.java), persistence and WebSocket chat.

The [invoice parser](RevWorkforce/src/main/java/org/example/workforce/service/InvoiceParserService.java) uses PDFBox and Ollama to extract expense details. Check extracted values against the original invoice before approving an expense.

## Local development

Start with JDK 17, Maven, MySQL and Node.js 22.12+ with npm. Use a disposable development database because the application can update its schema and seed reference data.

1. Review the [backend settings](RevWorkforce/src/main/resources/application.properties). Override `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` and `JWT_SECRET` locally. Use a generated signing secret.
2. Configure a test mailbox for email and OTP flows. For invoice extraction, point `ollama.base-url` at your local service and install the models selected by `ollama.model` and `ollama.vision-model`.
3. Start each application in a separate terminal from the repository root.

```sh
cd RevWorkforce
mvn spring-boot:run
```

```sh
cd RevWorkForce-Frontend
npm ci
npm start
```

Open `http://localhost:4200` for the portal and `http://localhost:8080/swagger-ui.html` for the API reference.

## Test the business rules

From `RevWorkforce`, run `mvn -Dtest=LeaveServiceTest test`. Read the [service tests](RevWorkforce/src/test/java/org/example/workforce/service/LeaveServiceTest.java) alongside the [employee controller tests](RevWorkforce/src/test/java/org/example/workforce/controller/EmployeeLeaveControllerTest.java) to distinguish business rules from HTTP handling.

For the same domain split across independently deployed services, see [RevWorkForce Microservices](https://github.com/Manish369-sherlock/RevWorkForce_Microservices).

