> Frontend Url: https://ptivote.vercel.app

### API Sections:

* [register](#register)
* [login](#login)
* [voter](#voter-user)
* [contestant](#contestants)

***

# Register
`URL:  /register`

### Endpoint
    - POST: /register

### Fields

     firstname: string  (Required)
     lastname: string  (Required)
     matricnum: string  (Required)
     phone: number (Required)
     dob: Date (Required)
     gender: string (Required)
     email: string  (Required)
     department: string (Required)


***


# Login
`URL: /login`

### Endpoint
    - POST: /login

### Request Fields
   
    voterId: string (Required)

### Example Response

    {
             user: USER | VOTER | null,
             voterId: string | null,
             isAuthenticated: boolean (Required),
             error: string
    }



***



# Voter (User)
`URL:  /voter`


### Endpoint
    - GET: /voter
    - POST: /voter
    - PATCH: /voter/{voter_id}
    - DELETE: /voter/{voter_id}


### Fields

        voterId: string | null
        isAuthenticated: boolean
        contestants_voted: {
             president: string
             vice_president: string
             sec_general: string
             sport_director: string
             financial_secretary: string
             financial_secretary_assistant: string
             social_director: string
             welfarer: string
             welfarer_assistant: string
        }


### Example Response

     voterId: 0x1Jay2024
     isAuthenticated: true
     contestants_voted: {
            "president": "Adebayo Oluwaseun",
            "vice_president": "Nkechi Okeke",
            "sec_general": "",
            "sport_director": "Abiola Ajayi",
            "financial_secretary": "Aminu Suleiman",
            "financial_secretary_assistant": "",
            "social_director": "Funmi Adeyemi",
            "welfarer": "Ibrahim Yusuf",
            "welfarer_assistant": "",
            "secretary_general": "Oluwatosin Balogun",
            "treasurer": "Bashir Mohammed"
     }


***



# Contestants
`URL:  /contestants`
	
### Endpoint
    - GET: /contestants
    - POST: /contestants
    - PATCH: /contestants/{contestant_id}
    - DELETE: /contestants/{contestant_id}

### Fields

      id: number    (Auto-Gen)
      name: string  (Required)
      image: string (Required)
      position: string (Required)
      tagline: string (optional)
      votes?: number (optional)


### Example Response
		
	[
  		{ 
  			name:  'Adebayo Oluwaseun', 
  			image:  'boy1', 
  			position:  'president', 
  			tagline:  '', 
  			votes:  100, 
  			id:  0 
  		},
  		{ 
  			name:  'Nkechi Okeke', 
  			image:  'girl3', 
  			position:  'vice_president', 
  			tagline:  '', 
  			votes:  145, 
  			id:  3 
  		},
  		{ 
  			name:  'Tope Afolabi', 
  			image:  'girl6', 
  			position:  'secretary_general', 
  			tagline:  '', 
  			votes:  200, 
  			id:  6 
  		},
  		{ 
  			name:  'Emeka Chukwuma', 
  			image:  'boy1', 
  			position:  'sport_director', 
  			tagline:  '', 
  			votes:  45, 
  			id:  9 
  		},
  		{ 
  			name:  'Chinonso Okoro', 
  			image:  'girl3', 
  			position:  'financial_secretary', 
  			tagline:  '', 
  			votes:  120, 
  			id:  12 
  		},
  		{ 
  			name:  'Funmi Adeyemi', 
  			image:  'girl6', 
  			position:  'social_director', 
  			tagline:  '', 
  			votes:  200, 
  			id:  15 
  		},
  		{ 
  			name:  'Ibrahim Yusuf', 
  			image:  'girl1', 
  			position:  'welfarer', 
  			tagline:  '', 
  			votes:  400, 
  			id:  18 
  		},
  		{ 
  			name:  'Ugochi Nwankwo', 
  			image:  'girl4', 
  			position:  'treasurer', 
  			tagline:  '', 
  			votes:  78, 
  			id:  21 
  		},
  		{ 
  			name:  'Tunde Bakare', 
  			image:  'ai1', 
  			position:  'assistant_secretary_general', 
  			tagline:  '', 
  			votes:  90, 
  			id:  24 
  		},
  		{ 
  			name:  'Chika Nnaji', 
  			image:  'ai2', 
  			position:  'assistant_secretary_general', 
  			tagline:  '', 
  			votes:  40, 
  			id:  25 
  		},
  		{ 
  			name:  'Olawale Ojo', 
  			image:  'girl1', 
  			position:  'public_relations_officer', 
  			tagline:  '', 
  			votes:  70, 
  			id:  27 
  		},
       ];


***


# Election
`URL:  /election`
	
### Endpoint
    - GET: /election
    - POST: /election
    - PATCH: /election

### Fields

      id: number    (Auto-Gen)
      startTime: Time  (Required)
      stopTime: Time (Required)
      no_of_hours: number (Required)
      isEnded: boolean (Required)
      contestants: CONTESTANTS[] (Required)
      winners: {
          president: string,
          vice_president: string,
          sec_general: string,
          sport_director: string,
          financial_secretary: string,
          financial_secretary_assistant: string,
          social_director: string,
          welfarer: string,
          welfarer_assistant: string,
          secretary_general: string,
          treasurer: string
      }



***

      

	
# Positions	 

    "president",
    "vice_president",
    "secretary_general",
    "sport_director",
    "financial_secretary",
    "social_director",
    "welfarer",
    "treasurer",
    "assistant_secretary_general",
    "public_relations_officer"


