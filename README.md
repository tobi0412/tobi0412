![Tobias Ves Losada · Software engineer in Buenos Aires](assets/D1.svg)

<p>I’m a software engineer at <b>DevRev</b>. I work with customers to debug production issues, build API integrations and improve AI agents.</p>

<img width="234" alt="Python, TypeScript, Java, React, PostgreSQL, Docker" src="assets/stack.svg">

<h3>Engineering notes</h3>

<details open><summary>What if two planners try to assign orders in the same courier pool?</summary>

<p>In DeliveryPool, I added a PostgreSQL transaction lock per courier pool. If another planner holds the lock, the second planner skips that attempt. Other pools can still run. <a href="https://github.com/tobi0412/pf-2025b-delivery-pool/commit/e2aa19648e10bcc37312ea98900b5d8993da5d38">See the lock implementation ↗</a></p>

</details>

<details><summary>What if a template changes mid-batch?</summary>

<p>I built Fabrikam, a recruiting portal that turns CVs into editable Word reports. Each job keeps the template version it started with, so a revision only affects new jobs. <a href="https://github.com/tobi0412/fabrikam-candidate-reports#how-it-works">Explore the report workflow ↗</a></p>

</details>

<details><summary>How does the agent know what a column means?</summary>

<p>In my LangGraph project, a reviewer approves table and column descriptions before the agent plans a query. I worked on the query agent, tracing and read-only SQL checks. <a href="https://github.com/tobi0412/langgraph-nl2sql-system#follow-a-question-through-the-system">Follow a query ↗</a></p>

</details>

<p><a href="mailto:tobiasveslosada@gmail.com"><img height="31" alt="Email Tobias" src="assets/email.svg"></a> <a href="https://www.linkedin.com/in/tobias-ves-losada"><img height="31" alt="LinkedIn" src="assets/linkedin.svg"></a></p>
