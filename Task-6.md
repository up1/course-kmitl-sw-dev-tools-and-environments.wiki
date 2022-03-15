## List of tasks
* Design pipeline + description
  * Frontend
  * Backend

* Create pipeline in http://128.199.188.21:8080/
  * Frontend (naming = team-`number`-frontend)
  * Backend (naming = team-`number`-backend)


* Example pipeline process
  1. Pull code from branch xxx
  2. Download dependency
  3. Scan code with Lint, SonarQube ... etc.
  4. Run unit test
  5. Create unit test report
  6. Run component test
  7. Create component test report
  8. Build or create software artifact
     * Docker image
     * Tagging or release
