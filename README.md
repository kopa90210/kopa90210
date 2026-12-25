# Ibrahim Ahmed

**.NET Developer · Full-Stack & AI Integration**

I build APIs with C# and ASP.NET Core and web applications with React. I’ve worked on internal business tools and e-commerce systems. I’m also the founder of **StyleGraph**, where I work with an AI engineer on personalized outfit recommendations.

Based in Cairo, Egypt · Open to .NET backend and full-stack roles

[Portfolio](https://ibrahim-ahmed-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ibrahim-ahmed-amin/)

## MyShop · From checkout to a live vendor update

When a shopper places an order, the backend stores it in PostgreSQL and sends a live update to the relevant vendor. Here’s where to follow that flow in the code.

| Step | Implementation |
| --- | --- |
| Process the order | [Order service](https://github.com/kopa90210/backend-arc/blob/main/src/Myshop.Application/Services/OrderService.cs) · [EF Core repository](https://github.com/kopa90210/backend-arc/blob/main/src/Myshop.Infrastructure/Repo/OrderRepo.cs) |
| Route the notification | [SignalR notifier](https://github.com/kopa90210/backend-arc/blob/main/src/Myshop.Api/Hubs/SignalROrderNotifier.cs) · [Order hub](https://github.com/kopa90210/backend-arc/blob/main/src/Myshop.Api/Hubs/OrderHubs.cs) |
| Update the dashboard | [React order hook](https://github.com/kopa90210/frontend-arc/blob/main/src/hooks/usevendororder.js) · [Vendor orders page](https://github.com/kopa90210/frontend-arc/blob/main/src/pages/VendorOrders.jsx) |

The [integration tests](https://github.com/kopa90210/backend-arc/tree/main/tests/Myshop.Api.Tests) cover cart ownership, admin permissions and the order hub.

[ASP.NET Core API](https://github.com/kopa90210/backend-arc) · [React storefront](https://github.com/kopa90210/frontend-arc)

## StyleGraph · Outfit recommendations from a real wardrobe

I built the web application with Next.js, TypeScript and Supabase. One challenge was keeping recommendations useful when a model suggested an item the user no longer owned. The application validates item IDs against the wardrobe and falls back to an available outfit if validation fails.

We’re testing the MVP with 20 early users. [Explore the source](https://github.com/kopa90210/fashion-mvp/tree/main2)
