## Conference

Represents a specific conference year/session with its major metadata, dates, and administration.

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`year` | PositiveSmallIntegerField | required | 2024 | Year of conference session
`start_date` | DateField | required | 2024-05-13 | First day of conference, at MUNOL usually Monday
`end_date` | DateField | required | 2024-05-18 | Last day of conference, at MUNOL usually Friday/Saturday
`annual_session` | PositiveSmallIntegerField | required | 23 | Incrementing session count, 2022 was the 25th
`theme` | CharField, max_length=100 | blank, null | "Climate Action" | Conference theme (optional)
`pre_registration_deadline` | DateTimeField | required | 2024-12-20 23:59 |
`final_registration_deadline` | DateTimeField | blank, null | 2025-03-12 23:59 | 
`position_paper_deadline` | DateTimeField | blank, null | 2025-04-27 23:59 | 
`chair_human` | CharField, max_length=50 | required | "Jane Doe" | 
`vice_chair_human` | CharField, max_length=50 | required | "John Doe" | 
`treasurer` | CharField, max_length=50 | required | "Max Mustermann" | 
`vice_treasurer` | CharField, max_length=50 | required | "Julia Example" | 

## School
Represents a school that is planning to attend the conference.
HOUSING_OPTIONS = 
STATUS_CHOICES = 

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`user` | OneToOneField(User) | required |   | Linked user object
`name` | CharField, max_length=50 | required | "Thomas-Mann-Schule" | Used for badges and certificates
`street` | CharField, max_length=50 | blank, null | "Hauptstraße 1" | Optional
`city` | CharField, max_length=50 | blank, null | "Lübeck" | Optional
`zipcode` | CharField, max_length=10 | blank, null | "23554" | Optional
`country` | CharField, max_length=50 | blank, null | "Germany" | Optional
`requested` | PositiveSmallIntegerField | blank, null | 25 | Requested number of students
`housing_delegates` | CharField, choices=HOUSING_OPTIONS, max_length=50 | blank | "hostel" | Housing for delegates
`housing_mun_directors` | CharField, choices=HOUSING_OPTIONS, max_length=50 | blank | "guest family" | Housing for MUN Directors
`registration_status` | CharField, choices=STATUS_CHOICES, max_length=50 | default=WAITING_FOR_PRE_REGISTRATION | "PRE_REGISTRATION_DONE" | Stage of registration
`fee_paid` | BooleanField | default=False | True | Whether pre-registration fee is paid
`arrival` | TextField | blank, null | "2025-05-12, 10:00, train station" | Arrival information
`departure` | TextField | blank, null | "2025-05-18, 17:00, train station" | Departure information
`comment` | TextField | blank, null | "Outstanding fees noted" | Internal notes

