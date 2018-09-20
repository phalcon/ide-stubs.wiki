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

#### To work on
| Component   | Completed On |
|-------------|--------------|
| Acl         |              |
| Annotations |              |
| Application |              |
| Assets      |              |
| Cache       |              |
| Cli         |              |
| Config      |              |
| Crypt       |              |
| Db          |              |
| Debug       |              |
| Di          |              |
| Dispatcher  |              |
| Exception   |              |
| Factory     |              |
| Filter      |              |
| Flash       |              |
| Forms       |              |
| Http        |              |
| Image       |              |
| Kernel      |              |
| Logger      |              |
| Mvc         |              |
| Queue       |              |
| Security    |              |
| Session     |              |
| Tag         |              |
| Translate   |              |
| Validation  |              |

#### Needs review
| Component   | Completed On |
|-------------|--------------|
| Events      |              |
| Escaper     |              |
| Registry    |              |

#### Completed
| Component   | Completed On |
|-------------|--------------|
| Loader      | 2018-09-20   |
| Paginator   | 2018-09-20   |
| Text        | 2018-09-20   |
| Version     | 2018-09-18   |
 
#### Escaper
- `_htmlEscapeMap` property does not seem to be used anywhere

#### Events
- `ManagerInterface` has different signature for `attach` and `fire` compared to `Manager`

#### Registry
- The documentation states that the component implements JsonSerializable and Serializable but cannot see in the code
- `valid()` and `current()` are not declared as `final`

