[Database Schema](https://drive.google.com/file/d/1yAy7L6yEohoCunBMNtxA2ZFawaXQQ3Ir/view?usp=sharing)

## Companies
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| name | string | not null, unique |
| email | string | not null, unique |
| hashed_password | string | not null, unique |
| profile_picture | string | | 
| background_image | string | |
| description | string | |
| num_employees | int | |
| founded | date | |
| location | string | |

## Industries 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| name | string | not null |

## Company Industries
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| company_id | int | not null, fk > companies.id |
| industry_id | int | not null, fk > industries.id |

## Perks 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| name | string | not null |
| company_id | int | fk > companies.id |

## Company Perks 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| perk_id | int | not null, fk > perks.id |
| company_id | int | fk > companies.id |

## Users 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| email | string | not null, unique |
| hashed_password | string | not null, unique |
| first_name | string | not null |
| last_name | string | not null |
| birthday | date | |
| description | text | |
| location | string | |
| current_job | string | |
| profile_picture | string | |
| background_image | string | |
| team_id | int | fk > teams.id |
| current_company | int | fk - companies.id |

## Employee_Approval
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| user_id | int | fk > users.id |
| validated | boolean | not null, default: false |

## Follows 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| user_id | int | fk > users.id |
| company_id | int | fk > companies.id |

## Teams 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| name | string | not null |
| company_id | int | fk > companies.id |

## Roles 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| title | string | not null |
| user_id | int | fk > users.id |
| company_id | int | fk > companies.id | 

## Reviews
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| rating | int | not null |
| work_life | int | |
| perks | int | |
| review | text | not null |
| reviewer_id | int | fk > users.id |
| company_id | int | fk > companies.id |
| user_id | int | fk > users.id | 

## Jobs 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| title | string | not null |
| description | text | not null |
| location | string | | 
| pay | int | | 
| company_id | int | fk > companies.id | 
| poster_id | int | fk > users.id |

## Save_for_later
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| job_id | int | fk > jobs.id |
| user_id | int | fk > users.id |

## Requirements 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| requirement | string | not null |
| job_id | int | fk > jobs.id |

## Applications 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| user_id | int | fk > users.id |
| job_id | int | fk > jobs.id |

## Conversations
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |

## Conversation Users 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| user_id | int | fk > users.id |
| conversation_id | int | fk > conversations.id |

## Messages
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| message | text | |
| image_url | string | |
| sender_id | int | fk > users.id |
| conversation_id | int | fk > conversations.id |

## Posts
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| description | text | | 
| image_url | string | |
| poster_id | int | fk > users.id |
| company_id | int | fk > companies.id |

## Comments 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| comment | string | |
| image_url | string | | 
| user_id | int | fk > users.id |
| post_id | int | fk > posts.id |

## Likes 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| post_id | int | fk > posts.id |
| comment_id | int | fk > comments.id |
| company_id | int | fk > companies.id |


## Projects 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| name | string | not null |
| description | text | | 
| start_date | date | |
| end_date | date | |
| location | string | |
| team_id | int | fk > teams.id |
| company_id | int | fk > companies.id |

## Components 
| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| component | string | not null |
| contents | text | |
| parent_id | int | fk > components.id |
| user_id | int | fk > users.id |
| project_id | int | fk > projects.id |
| team_id | int | fk > teams.id |
| company_id | int | fk > companies.id |

## Images

| Column | Type | Attributes |
|------------|----------|--------|
| id | int | pk |
| imageUrl | string | not null |
| user_id | int | fk > users.id |
| post_id | int | fk > posts.id |
| comment_id | int | fk > comments.id |
| project_id | int | fk > projects.id |
| team_id | int | fk > teams.id |
| company_id | int | fk > company.id |





