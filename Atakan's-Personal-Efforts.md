| Implemented APIs | Related Issue | Related Pull Request |
|------------|-----------|-----------|
| GET /recipes/{recipeId}/bookmarks | [#178](https://github.com/bounswe/bounswe2024group1/issues/178)| [#187](https://github.com/bounswe/bounswe2024group1/pull/187)  
| POST /recipes/{recipeId}/bookmarks | [#179](https://github.com/bounswe/bounswe2024group1/issues/179)| [#186](https://github.com/bounswe/bounswe2024group1/pull/186) 
| DELETE /recipes/{recipeId}/bookmarks | [#180](https://github.com/bounswe/bounswe2024group1/issues/180)| [#259](https://github.com/bounswe/bounswe2024group1/pull/259) 
| GET /dishes/{dishId} | [#294](https://github.com/bounswe/bounswe2024group1/issues/294) | [#295](https://github.com/bounswe/bounswe2024group1/pull/295) 
| PUT /users/{userId} | [#302](https://github.com/bounswe/bounswe2024group1/issues/302) | [#303](https://github.com/bounswe/bounswe2024group1/pull/303) 

| Implemented Unit Tests | Related Issue | Related Pull Request |
|------------|-----------|-----------|
| Dish Controller Unit Test | [#311](https://github.com/bounswe/bounswe2024group1/issues/311)| [#312](https://github.com/bounswe/bounswe2024group1/pull/312)  |

| Solved Bugs | Related Issue | Related Pull Request |
|------------|-----------|-----------|
| Missing Field GET recipe API | [#243](https://github.com/bounswe/bounswe2024group1/issues/243)| [#251](https://github.com/bounswe/bounswe2024group1/pull/251) |  
| Missing Fields in Response GET /users/me | [#250](https://github.com/bounswe/bounswe2024group1/issues/250)| [#265](https://github.com/bounswe/bounswe2024group1/pull/265) |  
| Refactor of Recipe Entity | [#271](https://github.com/bounswe/bounswe2024group1/issues/271)| [#272](https://github.com/bounswe/bounswe2024group1/pull/272), [#282](https://github.com/bounswe/bounswe2024group1/pull/282) |  
| Make Dishes Nullable | [#287](https://github.com/bounswe/bounswe2024group1/issues/287)| [#288](https://github.com/bounswe/bounswe2024group1/pull/288) |  
| Critical Bugs Appeared on Deployment | [#313](https://github.com/bounswe/bounswe2024group1/issues/313)| [#317](https://github.com/bounswe/bounswe2024group1/pull/317) |  

| Devops | Related Issue | Related Pull Request |
|------------|-----------|-----------|
| CI/CD for backend | [#119](https://github.com/bounswe/bounswe2024group1/issues/119)| [#132](https://github.com/bounswe/bounswe2024group1/pull/132), [#310](https://github.com/bounswe/bounswe2024group1/pull/310)  |

| Meeting Notes |
|------------|
|  [Backend Meeting Note 6 - 11.05.2024](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-6-%E2%80%90-11.05.2024)|
|  [Backend Meeting Note 5 - 10.05.2024](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-5-%E2%80%90-10.05.2024)|
|  [Backend Meeting Note 4 - 07.05.2024](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-4-%E2%80%90-07.05.2024)|
|  [Backend Meeting Note 3 - 06.05.2024](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-3-%E2%80%90-06.05.2024)|

* Contributed and reviewed class diagram.
* Arranged [Project Roadmap](https://github.com/orgs/bounswe/projects/54/views/4)

### Teamwork

* Worked with Enes for planning of backend implementations.
* Helped and reviewed Boray's and Ufuk's contributions.
* Communicated with Efe for solving production bugs.

## Lessons Learned

* Avoid cyclic dependencies for both backend services and entity mappings, which may cause infinite recursion. We should have designed them more carefully.
* Override toString method for safety in case of cyclic dependency.
* Do not forget OnCascade and text limit annotations.
* Avoid duplication of DTOs. There may be a lot of them at the end, which may cause complexity while solving bugs.
* Don't postpone unit test.