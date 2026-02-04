# Resume TOML Format

A standardized resume format using TOML for easy parsing and generation.

## Structure

### `[personal]`

Contact information and online presence.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Full name |
| `title` | string | no | Professional title |
| `email` | string | yes | Email address |
| `phone` | string | no | Phone number |
| `location` | string | no | City, State/Country |
| `linkedin` | string | no | LinkedIn profile URL |
| `github` | string | no | GitHub profile URL |
| `website` | string | no | Personal website URL |

### `[summary]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `text` | string | no | Professional summary or objective statement |

### `[[experience]]`

Array of work history entries. List in reverse chronological order.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `company` | string | yes | Company name |
| `title` | string | yes | Job title |
| `location` | string | no | Work location |
| `start_date` | string | yes | Start date (YYYY-MM format) |
| `end_date` | string | yes | End date or "present" |
| `highlights` | array | no | List of accomplishments/responsibilities |

### `[[education]]`

Array of educational background entries.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `institution` | string | yes | School/university name |
| `degree` | string | yes | Degree type (e.g., "Bachelor of Science") |
| `field` | string | yes | Field of study |
| `graduation_date` | string | yes | Graduation date (YYYY-MM format) |
| `gpa` | string | no | Grade point average |
| `honors` | array | no | List of honors/awards |
| `relevant_courses` | array | no | List of relevant coursework |

### `[skills]`

Skills organized by category. All fields are arrays of strings.

| Field | Type | Description |
|-------|------|-------------|
| `languages` | array | Programming languages |
| `frameworks` | array | Frameworks and libraries |
| `databases` | array | Database technologies |
| `tools` | array | Development tools and platforms |
| `practices` | array | Methodologies and practices |

### `[[certifications]]`

Array of professional certifications.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Certification name |
| `issuer` | string | yes | Issuing organization |
| `date` | string | yes | Date obtained (YYYY-MM format) |
| `credential_id` | string | no | Credential ID or verification code |

### `[[projects]]`

Array of notable projects.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Project name |
| `url` | string | no | Project URL |
| `description` | string | yes | Brief description |
| `technologies` | array | no | Technologies used |
| `highlights` | array | no | Notable achievements |

### `[[publications]]`

Array of articles, papers, or other publications.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | yes | Publication title |
| `publisher` | string | yes | Publisher or platform |
| `date` | string | yes | Publication date (YYYY-MM format) |
| `url` | string | no | Link to publication |

### `[languages]`

Spoken languages as key-value pairs where the key is the language and the value is proficiency level.

```toml
[languages]
English = "Native"
Spanish = "Conversational"
```

### `[[volunteer]]`

Array of volunteer experience.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization` | string | yes | Organization name |
| `role` | string | yes | Role/position |
| `start_date` | string | yes | Start date (YYYY-MM format) |
| `end_date` | string | yes | End date or "present" |
| `description` | string | no | Description of activities |

### `[references]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `available_upon_request` | boolean | no | Whether references are available |

## Example

See [resume.toml](resume.toml) for a complete example.

## Usage

Parse the TOML file with any TOML library:

**Python:**
```python
import tomllib

with open("resume.toml", "rb") as f:
    resume = tomllib.load(f)
```

**JavaScript/Node.js:**
```javascript
const TOML = require('@iarna/toml');
const fs = require('fs');

const resume = TOML.parse(fs.readFileSync('resume.toml', 'utf-8'));
```

**Rust:**
```rust
let resume: Resume = toml::from_str(&std::fs::read_to_string("resume.toml")?)?;
```

**Go:**
```go
var resume Resume
toml.DecodeFile("resume.toml", &resume)
```

## License

Apache 2.0 - See [LICENSE](LICENSE) for details.
