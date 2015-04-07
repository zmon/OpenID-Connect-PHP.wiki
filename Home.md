Welcome to the OpenID-Connect-PHP wiki!

SE CASES: Resident and Municipality, Login Flow and 




[THIS IS JUST EVAN LEARNING THE CONCEPTS]


1. Liquor License 
   1. Roles
      1. Applicant
         1. Person
            1. See attached OICD Standards
            2.  Birthdate
               1. Data: Birthdate
               2. Type: String
               3. Description: End-User’s Birthdate
            1. Aged 18- 20 years
               1. Data: Birthdate
               2. Type: Boolean
               3. Description: True if End-User has aged 18 years, but less than 20 years, otherwise false. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged between 18-20 years. 
            1. Aged 21 years
               1. Data: Birthdate
               2. Type: Boolean
               3. Description: True if the End-User has aged 21+ years, otherwise False. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged 21 years.
            1. Resident of Kansas City
               1. Locale, See attached OICD Standards
            1. Non-Felon
               1. Data: Felon Status 
               2. Type: boolean
               3. Description:  False if End-User’s felon status has been verified as non-felon, True if there End-User’s felon status is verified as felon; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felon status and the OP took affirmative measures to confirm the data against other URIs.  
         1. Payment 
      1. Regulated Industries in KCMO
         1.