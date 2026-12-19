GOAL TRACKER - iCM120
Open this folder in VS Code. Use Live Server on index.html, or run python -m http.server 8000 in this folder and open http://localhost:8000.
Bootstrap loads from a CDN. Offline demo stores goals, tasks and reminders in localStorage; it does not call the backend.
Live mode uses the API base URL in app.js. The coursework documents the routes and TaskModel but not full registration, goal, milestone, reminder or completion request schemas. Those field names are provisional and must be checked against the live OpenAPI schema. Live API requests have not been verified. Profile is read-only; trend and advanced dashboard filters are not implemented. Test using your own account before submitting.
