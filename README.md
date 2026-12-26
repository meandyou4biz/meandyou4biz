# Jinge Huang

**Hands-on engineering lead · Backend systems, AI and reliability**

I’ve led teams of 12–15 developers while continuing to write code, review changes and support production systems. My background is in C and C++. These days I also build backend services with TypeScript and Node.js and run SaaS applications on AWS.

I like bugs that only show up when two things happen at the same time. One of my favorites was figuring out what should happen when a user clicks **Stop** just as a background job starts.

## Selected work

### Triton · Open-source AI desktop application

I worked on cancellation and process cleanup. The challenge was to stop the right background jobs without interrupting unrelated work. I tracked which workflow owned each job and added cleanup for child processes during shutdown. I wrote 31 tests for workflow cancellation and 24 for background jobs.

### SaaS and browser automation

I operated software for paying customers, managed AWS deployments and investigated production incidents. I also used Playwright for browser automation and data collection. One issue I worked on was making sure Chrome shut down after a task without closing someone’s own browser session.

### Port ERP · Technical lead

Port staff asked for more fields to enter cargo and logistics information. When we traced the data across modules, we found that we could reuse some values and calculate others. That cut manual entry in a system the port used every day.

## How I work

I work directly with customers to understand what they’re trying to do. With my team, I like to turn tricky bugs into small examples we can reproduce and learn from together.

I use Claude Code and Codex to explore unfamiliar code, try solutions and review changes. When an AI suggests a fix, I want to know why it works and see a test that fails before the change and passes afterward.

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages and web | C, C++, TypeScript, JavaScript, Python, SQL, Vue.js |
| Backend and data | Node.js, REST APIs, PostgreSQL, MongoDB, SQLite |
| Infrastructure and testing | AWS, Docker, Linux, CI/CD, Playwright |
| Computer vision | OpenCV, OpenPose |

<details>
<summary>Earlier work in mobile, hardware and real-time systems</summary>

- **Cargo management** — Designed software that connected logistics workflows to operational equipment.
- **Dance pose evaluation** — Used Python, Qt, OpenPose and OpenCV to compare joint angles with a reference pose and score movements from 0 to 10.
- **Embroidery machine control** — Built a mobile app that communicated over Bluetooth and displayed real-time machine status with OpenGL.
- **Audio and video** — Developed real-time communication features on iOS and Android and worked on saving recordings reliably when sessions ended.
- **Other projects** — Built web and mobile tools for emergency management and bus routes, and ported Flash games to mobile devices.
- **Engineering design** — Worked with SolidWorks, ANSYS Fluent and COSMOS on ship models and engineering analysis.

</details>

Some of my work was built for employers and clients. I describe those projects here without publishing proprietary code.
