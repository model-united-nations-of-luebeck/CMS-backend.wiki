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
* HOUSING_OPTIONS = `hostel`, `guest family`, `other`
* STATUS_CHOICES = `WAITING_FOR_PRE_REGISTRATION`,`PRE_REGISTRATION_DONE`, `WAITING_FOR_FINAL_REGISTRATION`, `FINAL_REGISTRATION_DONE`, `CANCELED`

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

## MemberOrganization

Represents a UN member, observer, NGO, IGO, or other organization.
* STATUS_CHOICES = `member state`, `observer state`, `former member state`, `non-governmental organization`, `inter-governmental organization`, `UN sub-body`

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=50 | required | "Russia" | Common short name
`official_name` | CharField, max_length=150 | required | "Russian Federation" | Official name on UN documents
`placard_name` | CharField, max_length=50 | required | "Russia" | Best readable compromise for placard
`status` | CharField, choices=STATUS_CHOICES, max_length=50 | default=MEMBER_STATE | "member state" | Role in UN
`active` | BooleanField | default=False | True | Represented at this conference
`flag` | URLField, max_length=250 | blank, null | "https://..." | URL to SVG flag

## Location

Represents a conference venue that can be shown on a map.

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=100 | required | "Thomas-Mann-Schule" | Venue name
`latitude` | DecimalField, max_digits=9, decimal_places=6 | required | 53.860421 | Latitude
`longitude` | DecimalField, max_digits=9, decimal_places=6 | required | 10.713462 | Longitude
`zoom_level` | PositiveSmallIntegerField | required | 15 | Map zoom level 1–20
`address` | CharField, max_length=100 | required | "Thomas-Mann-Straße 14" | Street and number

## Room

Represents a room within a conference location, inherits all other fields from [`Location`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#location).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`room_number` | CharField, max_length=10 | required | "0.23" | Room identifier
`floor` | PositiveSmallIntegerField | required | 0 | Ground=0, first=1, etc.

## Person

Abstract model representing a human being. UUID used as primary key.


Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`id` | UUIDField | primary_key, default=uuid.uuid4 |   | Avoids ID guessing
`first_name` | CharField, max_length=50 | blank | "John" | Optional
`last_name` | CharField, max_length=50 | blank | "Doe" | Optional
`gender` | CharField, choices=GENDER_CHOICES, max_length=1 | default=FEMALE | "m" | Gender choice
`email` | EmailField | blank, null, unique | "john@example.com" | For passwordless login
`mobile` | PhoneNumberField | blank, null | "+491701234567" | Include country code
`birthday` | DateField | blank, null | 2005-05-01 | Optional
`pronouns` | CharField, max_length=50 | blank, null | "she/her" | Optional, also other pronoun combinations separated by "/" work

## Participant

Represents a participant in the conference. Inherits from [`Person`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#person).


Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`user` | OneToOneField(User) | blank, null |   | Linked user
`role` | CharField, max_length=15 | blank, editable=False | "delegate" | Conference role
`picture` | ImageField | blank, null |   | Passport-style badge photo
`extras` | TextField | blank, null | "Vegetarian" | Dietary or other info
`data_consent_time` | DateTimeField | blank, null | 2025-05-01 10:00 | When consent given
`data_consent_ip` | GenericIPAddressField | blank, null | "127.0.0.1" | IP of consent
`media_consent_time` | DateTimeField | blank, null | 2025-05-01 10:05 | Media consent time
`media_consent_ip` | GenericIPAddressField | blank, null | "127.0.0.1" | Media consent IP
`organizers_notice_time` | DateTimeField | blank, null | 2025-05-01 10:10| Organizer's notice confirmation time
`organizers_notice_ip` | GenericIPAddressField | blank, null|"127.0.0.1" | Organizer's notice confirmation IP

## Delegate

Main participants representing delegations in a forum. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`ambassador` | BooleanField | default=False | True | Is the delegation's ambassador
`first_timer` | BooleanField | default=True | False | First MUN conference
`represents` | ForeignKey(MemberOrganization) | required | Russia | Member organization represented
`school` | ForeignKey(School) | blank, null | "Thomas-Mann-Schule" | School attended
`forum` | ForeignKey(Forum) | required | "First Committee" | Forum the delegate participates in

## StudentOfficer

Chairs a forum. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`position_name` | CharField, max_length=100 | required | "Vice-Chairman of First Committee" | Full position title
`school_name` | CharField, max_length=50 | required | "Thomas-Mann-Schule" | School name
`forum` | ForeignKey(Forum) | blank, null | "First Committee" | Forum chaired
`plenary` | ForeignKey(Plenary) | blank, null | "General Assembly" | Optional plenary

## MUNDirector

Supervises school delegates. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`english_teacher` | BooleanField | default=True | True | Is English teacher
`school` | ForeignKey(School) | required | "Thomas-Mann-Schule" | School taught

## Executive

Organising team member. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`position_name` | CharField, max_length=50 | required | "Assistant Head of School Management" | Role
`school_name` | CharField, max_length=50 | default="Thomas-Mann-Schule" | "Thomas-Mann-Schule" | School name

## Staff

Conference staff member. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`position_name` | CharField, max_length=50 | required | "IT Staff" | Role
`school_name` | CharField, max_length=50 | default="Thomas-Mann-Schule" | "Thomas-Mann-Schule" | School name

## Advisor

Former participant supporting the conference. Inherits from [`Participant`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#participant).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`car` | BooleanField | default=False | True | Has a car available
`availability` | CharField, max_length=512 | blank, null | "Mon-Fri evenings" | Availability during conference
`experience` | CharField, max_length=512 | blank, null | "School Management 2013" | Prior MUN experience
`help` | CharField, max_length=512 | blank, null | "Logistics, registration" | Areas of help


## Event

Represents an event during the conference.


Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=100 | required | "Opening Ceremony" | Event name
`day` | DateField | required | 2025-05-13 | Event day
`start_time` | TimeField | required | 09:00 | Start time
`end_time` | TimeField | blank, null | 11:00 | End time
`info` | CharField, max_length=200 | blank, null | "Dress code: Formal" | Additional info
`location` | ForeignKey(Location) | blank, null |   | Event venue
`relevance` | MultiSelectField(choices=Participant.ROLE_CHOICES) | blank, null | ["delegate", "advisor"] | Roles relevant to event

## Plenary

Represents a plenary session of several forums, e.g. a General Assembly or ECOSOC.


Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=50 | required | "General Assembly" | Plenary name
`abbreviation` | CharField, max_length=10 | blank, null | "GA" | Short name
`location` | ForeignKey(Location) | blank, null |   | Venue
`lunches` | ManyToManyField(Lunch) | blank |   | Associated lunches

## Forum

Represents a UN body, usually a committee, council, or special conference.

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=50 | required | "First Committee" | Forum name
`abbreviation` | CharField, max_length=10 | blank, null | "GA1" | Short name
`subtitle` | CharField, max_length=75 | blank, null | "Disarmament and International Security" | Optional
`email` | EmailField | blank, null | "ga1@example.com" | Contact email
`room` | ForeignKey(Room) | blank, null |   | Assigned room
`plenary` | ForeignKey(Plenary) | blank, null |   | Parent plenary
`lunches` | ManyToManyField(Lunch) | blank |   | Associated lunches

## Issue

An agenda item in a forum.

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=256 | required | "Climate Change" | Official issue title
`forum`| ForeignKey(Forum) | required | "First Committee" | Forum in which it is debated

## Document

A PDF document for the conference.

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`name` | CharField, max_length=100 | required | "Rules of Procedure" | Document name
`file` | FileField | required | "documents/rules.pdf" | Document file
`created` | DateTimeField | auto_now_add=True | 2025-05-01 09:00 | Creation timestamp
`author` | CharField, max_length=100 | blank, null | "John Doe" | Document author

## ResearchReport

Background research report for one issue. Inherits from [`Document`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#document).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`issue` | ForeignKey(Issue) | required | "Climate Change" | Issue the report belongs to

## PositionPaper

A document stating a delegation’s position. Inherits from [`Document`](https://github.com/model-united-nations-of-luebeck/CMS-backend/wiki/Data-Model-Overview#document).

Field | Type | Constraints | Example | Notes
-- | -- | -- | -- | --
`delegate` | ForeignKey(Delegate) | required | "John Doe" | Authoring delegate
