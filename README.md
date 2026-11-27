# DM Jansunwayi Portal

**A bilingual frontend for department-wise case tracking and hearing management.**

Built around administrative workflows: view departments, find cases, review hearing dates and update case details. My contribution focuses on the **React frontend**. This public repository is a UI demonstration with mock users and case data; it is not an official public service endpoint.

![Department dashboard](screenshots/02-departments-dashboard.png)

## Explore the application

- Hindi and English interface text for administrative workflows.
- Department dashboards, case detail views and report screens.
- Search, filters and status indicators for reviewing cases.
- Separate admin and user views in the demonstration interface.

**Stack:** React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router

## Run locally

Install Node.js and npm, then:

```bash
git clone https://github.com/KeyToCoding/jansunwayi-portal-app.git
cd jansunwayi-portal-app
npm install
npm run dev
```

Open **http://localhost:8080**. For a production frontend bundle, run `npm run build`.

## Implementation guide

- [`src/contexts/AppContext.tsx`](src/contexts/AppContext.tsx): demonstration user context.
- [`src/pages/LoginPage.tsx`](src/pages/LoginPage.tsx): demo login flow.
- [`src/pages/CaseDetailPage.tsx`](src/pages/CaseDetailPage.tsx): case display and editing interface.

The demo login uses credentials defined in the frontend. It does not provide server-side authentication or authorization. Case screens use mock data; a production deployment needs a backend, persistent storage and enforced access controls.

<details>
<summary>More screenshots</summary>

![Login interface](screenshots/01-login-page.png)
![Case details](screenshots/03-case-details.png)
![Department report](screenshots/04-department-report.png)

</details>

## Author

[Kartikey Vishwakarma](https://github.com/KeyToCoding) · [LinkedIn](https://www.linkedin.com/in/kartikey28/)
