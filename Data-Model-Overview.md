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

