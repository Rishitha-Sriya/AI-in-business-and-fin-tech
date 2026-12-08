# SmartBiz Agent

AI-powered business automation demo (landing page, auth, dashboard, support agent, CRM, follow-ups, orders, reports, assistant).

## Run
Open `index.html` in a browser. No install needed.

## Structure
- `index.html` - page shell
- `css/styles.css` - theme (light/dark), layout, components
- `js/data.js` - demo customers, orders, follow-ups, chart data, AI reply logic
- `js/app.js` - views, navigation, auth, CRM, orders, reports, chat

## Next steps
Replace `ans()` in `js/data.js` with a call to a real LLM API via a backend, and swap demo arrays for a database.
