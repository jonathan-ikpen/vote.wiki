    contestants
    register
    user

# Voters
`URL:  /voters`

## Endpoint
    - GET: /voters
    - POST: /voters
    - PUT: /voters/{voter_id}
    - DELETE: /voters/{voter_id}

## Fields

     firstname: string
     lastname: string
     matricnum: string
     phone: number
     dob: Date
     gender: string
     email: string
     department: string


# Contestants
`URL:  /contestants`
	
## Endpoint
    - GET: /contestants
    - POST: /contestants
    - PUT: /contestants/{contestant_id}
    - DELETE: /contestants/{contestant_id}


## Fields
		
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

	
## Positions	 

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
