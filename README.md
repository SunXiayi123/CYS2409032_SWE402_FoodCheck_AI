# FoodCheck AI — SWE402 Coursework

Sun Xiayi · CYS2409032 · SWE402

## Complete submission download

[Download from the final release](https://github.com/SunXiayi123/CYS2409032_SWE402_FoodCheck_AI/releases/tag/v2.7-submission). Under **Assets**, select **CYS2409032_SWE402_Assignment.zip**.

The complete attachment contains the PDF report with cover and marking rubric, demonstration video (9:58), executed notebook, Docker Hub links, English instructions, and FoodCheck_AI_Source.zip with all application source, models, data and deployment files.

**Do not use the green Code > Download ZIP or the automatic Source code archives for the full application. Those contain this landing page only. Use the named Release attachment.**

## Local web application

Extract the assignment ZIP, then FoodCheck_AI_Source.zip. Follow the source README.md to configure your own private .env.docker. Start Docker Desktop in Linux-container mode, then run from the extracted source folder:

```powershell
docker compose --env-file .env.docker up -d
docker compose --env-file .env.docker ps
```

Wait for all four services (frontend, backend, MongoDB, Qdrant) to become healthy. Open on the same computer:

- Web application: http://127.0.0.1:18501/
- API / Swagger: http://127.0.0.1:18000/docs

This is a local Docker deployment, not a public hosted application. Hosted questions and Agent requests require a personal Gemini API key and available quota. Private credentials and database files are not included. A new installation has its own database, without the author’s private saved-task records.

## Published Docker images

- [Backend 2.7](https://hub.docker.com/r/cys2409032/foodcheck-backend/tags?name=2.7)
- [Frontend 2.6](https://hub.docker.com/r/cys2409032/foodcheck-frontend/tags?name=2.6)

Image digests are pinned in the supplied deployment configuration.
