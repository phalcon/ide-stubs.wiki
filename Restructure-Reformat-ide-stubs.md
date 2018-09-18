Tasks per component:
- Check the sources (cphalcon) manually to ensure that all methods defined in the zep files exist in the stubs
- Check all parameters that correspond to what each method accepts
- Check the return value of each method
- Reorganize the stubs to show:
-- Constants (sorted alphabetically)
-- Public properties  (sorted alphabetically)
-- Protected properties  (sorted alphabetically)
-- Public methods (sorted alphabetically)
-- Protected methods (sorted alphabetically)

| Component   | Status          | Completed On |
|-------------|-----------------|--------------|
| Acl         |                 |              |
| Annotations |                 |              |
| Application |                 |              |
| Assets      |                 |              |
| Cache       |                 |              |
| Cli         |                 |              |
| Config      |                 |              |
| Crypt       |                 |              |
| Db          |                 |              |
| Debug       |                 |              |
| Di          |                 |              |
| Dispatcher  |                 |              |
| Escaper     |                 |              |
| Events      |                 |              |
| Exception   |                 |              |
| Factory     |                 |              |
| Filter      |                 |              |
| Flash       |                 |              |
| Forms       |                 |              |
| Http        |                 |              |
| Image       |                 |              |
| Kernel      |                 |              |
| Loader      |                 |              |
| Logger      |                 |              |
| Mvc         |                 |              |
| Paginator   |                 |              |
| Queue       |                 |              |
| Registry    | Ongoing - `Q`   |              |
| Security    |                 |              |
| Session     |                 |              |
| Tag         |                 |              |
| Translate   |                 |              |
| Validation  |                 |              |
| Version     | Completed       | 2018-09-18   |
 
#### Registry
- The documentation states that the component implements JsonSerializable and Serializable but cannot see in the code
- `valid()` and `current()` are not declared as `final`
