# Client Score Calculation System Documentation

## Overview
The client score calculation system is used to evaluate and rank applications for educational scholarships or financial aid. The system calculates a total score based on multiple criteria including financial status, military service, work status, and administrative assessments.

## System Architecture

### Components
1. **Backend Calculation** (`Applications.php`)
   - `get_client_points()` - Calculates client-specific points
   - `calc_points()` - Calculates admin assessment points
   - Configuration stored in database (app_id: 55555)

2. **Frontend Calculation** (`main-mefal.js`, `main-melga.js`)
   - Real-time score preview for users
   - Mirrors backend calculation logic

3. **API Endpoint** (`/get-client-points`)
   - Returns calculated points for applications

## Scoring Criteria

### 1. Client Points (`get_client_points`)

#### Basic Criteria
| Criteria | Condition | Default Score | Configurable |
|----------|-----------|---------------|--------------|
| **Institution Class** | Not "אחר" (Other) | +0.5 | Yes (`instution_class`) |
| **Permanent Military Service** | "yes" | +0.3 | Yes (`permanent_server`) |
| **Combat Veteran** | "yes" | +0.5 | Yes (`combat_warrior`) |
| **Currently Working** | "yes" | +0.25 | Yes (`work`) |

#### Tuition-Based Scoring
| Net Tuition Amount* | Score | Configurable |
|---------------------|-------|--------------|
| > 20,000 NIS | +0.5 | Yes (`amount_scholarship1`) |
| 12,000 - 20,000 NIS | +0.25 | Yes (`amount_scholarship2`) |
| < 12,000 NIS | +0 | - |

*Net Tuition = Tuition Fees - Scholarship Amount

#### Financial Hardship (Major Bonuses)
| Marital Status | Additional Conditions | Score |
|----------------|----------------------|-------|
| **Single (רווק)** | Father not working AND Mother not working | +9.0 |
| **Married (נשוי)** | Spouse not working AND Applicant not working | +9.0 |
| **Divorced (גרוש)** | Applicant not working | +9.0 |

### 2. Admin Points (`calc_points`)

#### Income Assessment Rows
The system calculates points based on 6 different assessment rows:

| Row | Calculation Formula | Description |
|-----|-------------------|-------------|
| **Row 1** | `(July + June + May income) ÷ 3 ÷ family_size` | Average monthly income per person |
| **Row 2** | `Assessment amount ÷ 12 ÷ family_size` | Monthly assessment per person |
| **Row 3** | `(July + June + May income) ÷ 3 ÷ family_size` | Alternative income calculation |
| **Row 4** | `Assessment amount ÷ 12 ÷ family_size` | Alternative assessment |
| **Row 5** | `Assessment amount ÷ 12 ÷ family_size` | Additional assessment type |
| **Row 6** | `Assessment amount ÷ 12 ÷ family_size` | Final assessment type |

#### Welfare & Professional Assessment
| Assessment Type | Value | Score | Configuration Key |
|----------------|-------|-------|-------------------|
| **Welfare Score** | 5 | Variable | `welfare_score5` |
| **Welfare Score** | 10 | Variable | `welfare_score10` |
| **General Impression** | 5 | Variable | `general_impression` |

## Final Score Calculation

### Formula
```
Total Score = Client Points + Admin Points
```

### Special Rules
1. **Minimum Years Requirement**: If `number_of_years < 4`, total score is set to **0** (disqualified)
2. **Score Storage**: Final scores are stored in `apps_meta` table with keys:
   - `points` - Client points
   - `admin_points` - Admin assessment points

## Configuration Management

### Database Configuration (app_id: 55555)
All scoring values are configurable through the `apps_meta` table:

| Meta Name | Purpose | Default Value |
|-----------|---------|---------------|
| `instution_class` | Institution class bonus | 0.5 |
| `permanent_server` | Military service bonus | 0.3 |
| `combat_warrior` | Combat veteran bonus | 0.5 |
| `work` | Work status bonus | 0.25 |
| `amount_scholarship1` | High tuition bonus | 0.5 |
| `amount_scholarship2` | Medium tuition bonus | 0.25 |
| `welfare_score5` | Welfare assessment (level 5) | Variable |
| `welfare_score10` | Welfare assessment (level 10) | Variable |
| `general_impression` | Professional impression | Variable |

### Updating Configuration
```sql
-- Example: Update institution class bonus
UPDATE apps_meta 
SET meta_value = '0.7' 
WHERE app_id = 55555 AND meta_name = 'instution_class';
```

## API Usage

### Get Client Points
```
GET /get-client-points?app_id={application_id}
```

**Response**: Numeric score value

### Calculate Points for Application
```php
// Backend usage
$client_points = Applications::get_client_points($app_id);
$admin_points = Applications::calc_points($app_id);
$total_score = $client_points + $admin_points;
```

## Frontend Integration

### JavaScript Calculation
The frontend provides real-time score calculation using the `userpoints()` function:

```javascript
function userpoints() {
    var points = 0;
    
    // Institution class
    if ($('#instution_class').val() != "אחר") {
        points += 0.5;
    }
    
    // Military service
    if ($('input[name="permanent_server"]:checked').val() == "yes") {
        points += 0.3;
    }
    
    // Combat veteran
    if ($('input[name="combat_warrior"]:checked').val() == "yes") {
        points += 0.5;
    }
    
    // Work status
    if ($('input[name="work"]:checked').val() == "yes") {
        points += 0.25;
    }
    
    // Tuition calculation
    var netTuition = Number($('input[name="tuition_fees"]').val()) - 
                     Number($('input[name="amount_scholarship"]').val());
    if (netTuition > 15000) {
        points += 0.5;
    } else {
        points += 0.25;
    }
    
    // Financial hardship scenarios
    var marital = $('input[name="marital_status"]:checked').val();
    if (marital == "רווק" && 
        $('input[name="workdad"]:checked').val() == "no" && 
        $('input[name="workmother"]:checked').val() == "no") {
        points += 9;
    }
    
    return points;
}
```

## Data Flow

1. **Application Submission**
   - User fills form with personal/financial information
   - Frontend calculates preview score using `userpoints()`
   - Form submitted to backend via API

2. **Backend Processing**
   - `get_client_points()` calculates client score
   - `calc_points()` calculates admin assessment
   - Scores stored in database

3. **Admin Review**
   - Admin can add welfare/impression scores
   - Final score recalculated and stored

4. **Export/Reporting**
   - Scores included in application exports
   - Used for ranking and decision making

## Security Considerations

- Score calculations use encrypted data when available
- Configuration values stored securely in database
- API endpoints protected by CORS middleware
- Logging enabled for debugging score calculations

## Troubleshooting

### Common Issues
1. **Score showing as 0**: Check if `number_of_years < 4`
2. **Missing configuration**: Verify config values exist for app_id 55555
3. **Calculation mismatch**: Compare frontend vs backend logic
4. **Encrypted data**: Ensure proper decryption for financial data

### Debug Logging
The system includes extensive logging:
```php
Log::debug('Client points calculated: ' . $points);
Log::debug('Admin points: ' . $admin_points);
```

## Examples

### Example Score Calculation

**Applicant Profile:**
- Institution: University (not "אחר")
- Military: Permanent service veteran
- Combat: Yes
- Work: Currently working
- Tuition: 18,000 NIS
- Scholarship: 3,000 NIS
- Marital: Single
- Parents: Both not working

**Client Points Calculation:**
```
Institution class: +0.5
Permanent server: +0.3
Combat warrior: +0.5
Work status: +0.25
Net tuition (15,000): +0.25
Financial hardship: +9.0
Total Client Points: 10.8
```

**Admin Points:** (Example)
```
Income assessment: 2.5
Welfare score (5): +1.0
General impression (5): +0.5
Total Admin Points: 4.0
```

**Final Score:** 10.8 + 4.0 = **14.8 points**

### Configuration Example

```sql
-- Set up scoring configuration
INSERT INTO apps_meta (app_id, meta_name, meta_value) VALUES
(55555, 'instution_class', '0.5'),
(55555, 'permanent_server', '0.3'),
(55555, 'combat_warrior', '0.5'),
(55555, 'work', '0.25'),
(55555, 'amount_scholarship1', '0.5'),
(55555, 'amount_scholarship2', '0.25'),
(55555, 'welfare_score5', '1.0'),
(55555, 'welfare_score10', '2.0'),
(55555, 'general_impression', '0.5');
```

## Database Schema

### Relevant Tables

#### `applications`
- `id` - Application ID
- `sender` - Applicant name (encrypted)
- `email` - Contact email (encrypted)
- `form_id` - Form type
- `status` - Application status

#### `apps_meta`
- `app_id` - Reference to application
- `meta_name` - Field name
- `meta_value` - Field value (may be encrypted)
- Key fields: `points`, `admin_points`, `welfare_score`, `general_impression`

#### Configuration Storage
All configuration values stored in `apps_meta` with `app_id = 55555`

## Integration Points

### Form Types
The scoring system is used with specific form types:
- **Form 10**: Peace Factory Scholarship
- **Forms 11-18**: Various educational aid applications

### Status Workflow
1. **Status 0**: New application
2. **Status 1**: Under review
3. **Status 2**: Additional documents required
4. **Status 3**: Approved (scores calculated)
5. **Status 4**: Rejected
6. **Status 5**: Cancelled

### Export Integration
Scores are included in application exports for:
- Administrative reporting
- Decision making
- Statistical analysis

## Performance Considerations

- Score calculations cached in database
- Configuration values cached to avoid repeated queries
- Bulk calculations optimized for export operations
- Logging can be disabled in production for performance

## Maintenance

### Regular Tasks
1. **Review Configuration**: Annually review scoring criteria
2. **Data Cleanup**: Archive old applications and scores
3. **Performance Monitoring**: Monitor calculation performance
4. **Security Audit**: Review access to scoring configuration

### Backup Considerations
- Configuration values (app_id 55555) are critical
- Score data should be included in regular backups
- Test restoration procedures regularly

## Version History
- **v1.0**: Initial implementation with basic scoring
- **v2.0**: Added configurable scoring values
- **v3.0**: Added encryption support for sensitive data
- **v3.1**: Enhanced financial hardship calculations
- **v3.2**: Added API endpoint for real-time calculations

---

**Document Version**: 1.0
**Last Updated**: 2025-01-03
**Author**: System Documentation
**Review Date**: 2025-07-01
