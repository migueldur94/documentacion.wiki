# SonarQube

##  Maven
mvn sonar:sonar \
  -Dsonar.projectKey=<project_key> \
  -Dsonar.projectName=<project_name> \
  -Dsonar.projectVersion=<project_version> \
  -Dsonar.sources=<path_to_source_files> \
  -Dsonar.host.url=<sonarqube_url> \
  -Dsonar.login=<authentication_token> \
  -Dsonar.scm.revision=<previous_version>