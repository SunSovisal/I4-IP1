Week 6 – Answers

1. Is DELETE still idempotent?
Yes. Idempotent means that sending the same request once or many times leaves the server in the same state. After the first or the tenth DELETE /events/2, event 2 does not exist. Idempotency is about the effect on the resource, not the response, so a different status code (204 the first time, 404 after) is allowed. Compare POST, where each repeat creates another event.

2. Who blocks the response when CORS is not configured?
The browser blocks it. The request does reach the API, and the API does answer. But the page comes from http://localhost:5173 and the API is on http://localhost:3000, which is a different origin, so the browser's same-origin policy hides the response from the JavaScript unless it includes an Access-Control-Allow-Origin header for that origin. curl is not a browser and does not enforce this policy, so it shows the response as it is.

3. Who creates EventsService?
Nest's dependency injection container creates it, when the app starts (NestFactory.create(AppModule)). Nest sees that EventsService is a provider in EventsModule, and that EventsController and BookingsService ask for it in their constructors. It creates one instance (providers are singletons by default) and passes that same instance to everything that needs it. That is why a booking changes the booked count that GET /events shows.

4. A client sends "booked": 50 – what refuses it?
The ValidationPipe option forbidNonWhitelisted: true in src/setup.ts refuses it with 400 "property booked should not exist", because CreateEventDto has no booked field. Without that option, whitelist: true would still silently remove booked, and the event would be created with booked: 0. Without both options, booked would reach the service. Only the order in create() (booked: 0 after ...dto) would then stop a client from setting it.

5. Why is the "not enough seats" rule in BookingsService?
The service holds the data and the business rules, and every booking goes through it. Anyone can skip the Vue form and send a request with curl, so a check in the browser only improves the user experience and protects nothing. The controller should only translate HTTP into service calls. A rule there would be tied to one route and would be missed by the unit tests. In the service, the seat check and the booked += seats update happen together on the server, with the current data.
