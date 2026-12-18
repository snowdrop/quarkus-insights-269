# OpenRewrite baseline: Spring Boot to Quarkus

This is a small experiment that migrates a Spring Boot app to Quarkus with OpenRewrite recipes.
It is driven by `mtool`, a rules-based CLI.
We can use it as a baseline.

## What is in the repo

| Path | What it is |
|------|------------|
| `applications/spring-boot-todo-app` | The source app: Spring MVC, Thymeleaf, Spring Data JPA, MySQL. |
| `applications/cookbook/rules/quarkus-spring` | 8 YAML rules, in order: BOM, dependencies, REST annotations, properties, controller methods, tests. |
| `applications/spring-boot-todo-app/rewrite.yml` | The composite recipe `dev.snowdrop.openrewrite.java.SpringToQuarkus` that the rules produce. |
| `applications/spring-boot-todo-app-quarkus` | The app after the migration, for comparison. |
| `scripts/todo-app-rewrite.patch` | The expected patch. |

## How it works

Each rule has a condition and a list of OpenRewrite recipes.
Example: `020-springboot-to-quarkus-rest-annotations.yaml`.

```yaml
when:
  condition: |
    java.annotation is 'org.springframework.stereotype.Controller'
instructions:
  openrewrite:
    - recipeList:
        - org.openrewrite.java.ChangeType:
            oldFullyQualifiedTypeName: org.springframework.stereotype.Controller
            newFullyQualifiedTypeName: org.springframework.web.bind.annotation.RestController
      gav:
        - dev.snowdrop.mtool:openrewrite-recipes:1.0.6
        - org.openrewrite:rewrite-java:8.73.0
```

There are two steps:

1. `mtool analyze` checks each condition against the code.
   It writes a JSON report with the recipes of the rules that matched.
   This report is the migration plan.
2. `mtool transform` reads the plan and runs the recipes with OpenRewrite.

The rules use standard recipes (`AddDependency`, `ChangeType`, `ChangePropertyKey`, `DeleteProperty`...).
They also use some custom recipes from `dev.snowdrop.mtool:openrewrite-recipes`:
`ReplaceMethodBodyContent`, `ChangeMethodReturnType`, `RemoveMethodParameters`, `AddThrowMethodException`, `AddQuarkusMavenPlugin`.

## Prerequisites

- Java 21 or later
- Maven 3.9 or later
- [jbang](https://www.jbang.dev/)
- Podman or Docker, for MySQL

## Run it

Install the CLI and copy the app and the rules into a work folder:

```bash
jbang app install --force "mtool@snowdrop/quarkit/1.0.6"
mtool --version   # 1.0.6

git clone https://github.com/snowdrop/quarkus-insights-269.git
mkdir -p /tmp/or-baseline
cp -r quarkus-insights-269/applications/spring-boot-todo-app quarkus-insights-269/applications/cookbook /tmp/or-baseline/
cd /tmp/or-baseline
```

Start MySQL:

```bash
podman run --detach --name mysql_todo_db --publish 3306:3306 \
  --env MYSQL_ROOT_PASSWORD=root --env MYSQL_DATABASE=todo mysql:9.5
```

Optional: check that the Spring Boot app works first.
Run `mvn spring-boot:run` in `spring-boot-todo-app`, then open http://localhost:8081.

Analyze the app:

```bash
mtool analyze ./spring-boot-todo-app -r ./cookbook/rules/quarkus-spring
jq . ./spring-boot-todo-app/analysing-openrewrite-report_*.json | less
```

Add `-o html` to get an HTML report.

Migrate the app:

```bash
mtool transform ./spring-boot-todo-app --dry-run   # writes a patch, changes nothing
less ./spring-boot-todo-app/target/rewrite/rewrite.patch
mtool transform ./spring-boot-todo-app             # applies the changes
```

Run the migrated app:

```bash
cd spring-boot-todo-app
mvn quarkus:dev
curl http://localhost:8080/home
curl -X POST http://localhost:8080/home -H "Content-Type: application/json" \
  -d '{"title": "Task 1", "description": "First task", "dueDate": "2026-12-24"}'
```

## Results

What works:

- The pom moves to the Quarkus BOM, Quarkus dependencies and the Quarkus Maven plugin.
- `application.properties` moves from `spring.*` to `quarkus.*`.
- `@SpringBootTest` becomes `@QuarkusTest`.
- The REST endpoints work on Quarkus, through the Spring compatibility extensions.

What does not work:

- The web UI.
  OpenRewrite has no recipe to migrate Thymeleaf templates to Qute.
  The rules only replace the dependency.

## Limits

- The rules are deterministic, reproducible and easy to audit.
- But you need one rule for each pattern.
- Some recipes are specific to this app.
  For example, the `TaskController` recipes have a fixed `methodPattern` and a fixed replacement body.
  They do not work on another app without changes.
