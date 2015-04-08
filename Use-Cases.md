USE CASES FOR THE PROTOTYPE JAM APRIL 24th AND 25th


The two use cases below are meant to illustrate OIDC architecture when the IdP is a private entity and the City is the Client and also if the City is a IdP providing authorization for a more traditional web Client, say a start-up company participating in the Cisco KCMO living labs initiative. 


Login Flow Use Case for Municipal Digital Service to End-User Use Case: 


1. Roles
   1. End-User
      1. City Resident seeking to sing into a “Municipal Digital Service.” 
   1. Municipal Digital Service (“MDS”)
      1. Universal, Persistent Login that Incorporates all City Services. 
   1. Identity Provider (“IdP”)
      1. In this use case it would be Google, Facebook, Bing, Twitter, etc. 
      2. Houses both the Authorization Server and the Resource Server
         1. Authorization Server provides the authenticating power
         2. Resource Server houses the data the End-User has “stored”
1. Action
   1. User wants to login into the City Digital Service without using a password and have persistent information retained over the course of time, different transactions and departments. 
   2. City wants to alleviate the burden of housing secured data, ie passwords etc. Also the city wants all MDS to work with more interoperability. 
1. Data 
   1. End-User/Resident
      1. Standard Claims for basic log-in to City
         1. Subject ID
         2. Name
         3. Locale
         4. Phone Number
         5. Physical Address
         6. Email Address
         7. Gender
   1. Client/MDS
1. Flow for Login
   1. MDS Prepares an Authorization Request Containing the following request parameters.
      1. Standard Claims for basic log-in to City
         1. Subject
         2. Name
         3. Nickname 
         4. Preferred User Name
         5. Locale
         6. Phone Number
         7. Physical Address
         8. Email Address
         9. Gender
         10. Birthdate
   1. MDS sends request to Authorization Server
   2. Authorization Server Authenticates the End-User
      1. Sub ID
         1. Data: Sub
         2. Type: String
         3. Description: Subject-Identifier for the End-User at the Issuer
      1. Name - William Evan Absher, Esq. 
         1. Data: Name
         2. Type: String
         3. Description: End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences.
      1. Nickname - Evan
         1. Data: Nickname
         2. Type: String
         3. Description: Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael.
      1. Preferred User Name - @lawgod
         1. Data: Prefered User name
         2. Type: String
         3. Description: Shorthand name by which the End-User wishes to be referred to at the RP, such as janedoe or j.doe. This value MAY be any valid JSON string including special characters such as @, /, or whitespace. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
      1. Locale - West Bottoms, Kansas City, Mo U.S. 
         1. Data: Relative Geographic Location 
         2. Type: String 
         3. Description: End-User's locale, represented as a BCP47 [RFC5646] language tag. This is typically an ISO 639-1 Alpha-2 [ISO639‑1] language code in lowercase and an ISO 3166-1 Alpha-2 [ISO3166‑1] country code in uppercase, separated by a dash. For example, en-US or fr-CA. As a compatibility note, some implementations have used an underscore as the separator rather than a dash, for example, en_US; Relying Parties MAY choose to accept this locale syntax as well. Also since the municipality is the client it could be possible to implement ‘neighborhood’ type localities. Possibly even council districts. 
      1. Phone number - 816-789-9090
         1. Data: Phone Number
         2. Type: String
         3. Description: End-User's preferred telephone number. E.164 [E.164] is RECOMMENDED as the format of this Claim, for example, +1 (425) 555-1212 or +56 (2) 687 2400. If the phone number contains an extension, it is RECOMMENDED that the extension be represented using the RFC 3966 [RFC3966] extension syntax, for example, +1 (604) 555-1234;ext=5678.
         4. Data: Phone Number Verification
         5. Type: Boolean
         6. Description: True if the End-User's phone number has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this phone number was controlled by the End-User at the time the verification was performed. The means by which a phone number is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating. When true, the phone_number Claim MUST be in E.164 format and any extensions MUST be represented in RFC 3966 format.
      1. Physical Address - 1308 w 11th St, Kansas City, Mo 64101
         1. Data: Physical Address
         2. Type: JSON Object
         3. Description: End-User's preferred postal address. The value of the address member is a JSON [RFC4627] structure containing some or all of the members defined in Section 5.1.1.
      1. Email - awesomerichlawyer@lawgod.com
         1. Data: email address
         2. Type: String 
         3. Description: End-User's preferred e-mail address. Its value MUST conform to the RFC 5322 [RFC5322] addr-spec syntax. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
         4. Data: Email Verified
         5. Type: Boolean
         6. Description: True if the End-User's email address has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this e-mail address was controlled by the End-User at the time the verification was performed. The means by which an e-mail address is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
      1. Gender - male
         1. Data: Gender
         2. Type: String 
         3. Description: End-User's gender. Values defined by this specification are female and male. Other values MAY be used when neither of the defined values are applicable.
      1. Birthdate - 12/25/1983
         1. Data: Birthdate
         2. Type: String
         3. Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
   1. Authorization server obtains End-User Consent/Authorization
   2. Authorization server sends the end-user back to the MDS with Authorization Code 
   3. MDSt requests a response using the Authorization Code at the Token Endpoint.
   4. MDS receives a response that contains an ID Token and Access Token in the response body.
   5. MDS validates the ID token and retrieves the End-User's Subject Identifier.


Login Flow Use Case for Municipal IdP for Third-Party Relying Parties to End-User Use Case: 


1. Roles
   1. End-User
      1. City Resident seeking to sing into a “Municipal Digital Service.” 
   1. Client, ala Google or Smart Cities Company
      1. Desires access to End-User account, but might be an untrusted party. 
      2. This could still be an MDS, these two use cases are not mutually exclusive in this regard. The City could both be the IdP 
   1. Municipal IdP
      1. Universal, Persistent Login that Incorporates all City Services.
      2. Houses both the Authorization Server and the Resource Server
         1. Authorization Server provides the authenticating power
         2. Resource Server houses the data the End-User has “stored”
         3. PRovides this service either directly through a City department or enterprise, ala Water Department, or
         4. as a pseudo-utility through a regulated private company.
1. Action
   1. User wants to login into the City Digital Service without using a password and have persistent information retained over the course of time, different transactions and departments. 
   2. City wants to alleviate the burden of housing secured data, ie passwords etc. Also the city wants all MDS to work with more interoperability. 
1. Data 
   1. End-User/Resident
      1. Standard Claims for basic log-in to City
         1. Subject ID
         2. Name
         3. Locale
         4. Phone Number
         5. Physical Address
         6. Email Address
         7. Gender
   1. Client/MDS
1. Flow for Login
   1. Client Prepares an Authorization Request Containing the following request parameters.
      1. Standard Claims for basic log-in to City
         1. Subject
         2. Name
         3. Nickname 
         4. Preferred User Name
         5. Locale
         6. Phone Number
         7. Physical Address
         8. Email Address
         9. Gender
         10. Birthdate
   1. Client sends request to Authorization Server
   2. Authorization Server Authenticates the End-User
      1. Sub ID
         1. Data: Sub
         2. Type: String
         3. Description: Subject-Identifier for the End-User at the Issuer
      1. Name - William Evan Absher, Esq. 
         1. Data: Name
         2. Type: String
         3. Description: End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences.
      1. Nickname - Evan
         1. Data: Nickname
         2. Type: String
         3. Description: Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael.
      1. Preferred User Name - @lawgod
         1. Data: Prefered User name
         2. Type: String
         3. Description: Shorthand name by which the End-User wishes to be referred to at the RP, such as janedoe or j.doe. This value MAY be any valid JSON string including special characters such as @, /, or whitespace. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
      1. Locale - West Bottoms, Kansas City, Mo U.S. 
         1. Data: Relative Geographic Location 
         2. Type: String 
         3. Description: End-User's locale, represented as a BCP47 [RFC5646] language tag. This is typically an ISO 639-1 Alpha-2 [ISO639‑1] language code in lowercase and an ISO 3166-1 Alpha-2 [ISO3166‑1] country code in uppercase, separated by a dash. For example, en-US or fr-CA. As a compatibility note, some implementations have used an underscore as the separator rather than a dash, for example, en_US; Relying Parties MAY choose to accept this locale syntax as well. Also since the municipality is the client it could be possible to implement ‘neighborhood’ type localities. Possibly even council districts. 
      1. Phone number - 816-789-9090
         1. Data: Phone Number
         2. Type: String
         3. Description: End-User's preferred telephone number. E.164 [E.164] is RECOMMENDED as the format of this Claim, for example, +1 (425) 555-1212 or +56 (2) 687 2400. If the phone number contains an extension, it is RECOMMENDED that the extension be represented using the RFC 3966 [RFC3966] extension syntax, for example, +1 (604) 555-1234;ext=5678.
         4. Data: Phone Number Verification
         5. Type: Boolean
         6. Description: True if the End-User's phone number has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this phone number was controlled by the End-User at the time the verification was performed. The means by which a phone number is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating. When true, the phone_number Claim MUST be in E.164 format and any extensions MUST be represented in RFC 3966 format.
      1. Physical Address - 1308 w 11th St, Kansas City, Mo 64101
         1. Data: Physical Address
         2. Type: JSON Object
         3. Description: End-User's preferred postal address. The value of the address member is a JSON [RFC4627] structure containing some or all of the members defined in Section 5.1.1.
      1. Email - awesomerichlawyer@lawgod.com
         1. Data: email address
         2. Type: String 
         3. Description: End-User's preferred e-mail address. Its value MUST conform to the RFC 5322 [RFC5322] addr-spec syntax. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
         4. Data: Email Verified
         5. Type: Boolean
         6. Description: True if the End-User's email address has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this e-mail address was controlled by the End-User at the time the verification was performed. The means by which an e-mail address is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
      1. Gender - male
         1. Data: Gender
         2. Type: String 
         3. Description: End-User's gender. Values defined by this specification are female and male. Other values MAY be used when neither of the defined values are applicable.
      1. Birthdate - 12/25/1983
         1. Data: Birthdate
         2. Type: String
         3. Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
   1. Authorization server obtains End-User Consent/Authorization
   2. Authorization server sends the end-user back to the Client with Authorization Code 
   3. Clien requests a response using the Authorization Code at the Token Endpoint.
   4. Client receives a response that contains an ID Token and Access Token in the response body.
   5. Client validates the ID token and retrieves the End-User's Subject Identifier.

1. Liquor License Claims, Drawn from the Employee Liquor Permit Application
   1. Roles
      1. Applicant
         1. Person
            1. See attached OICD Standards
               1. Resident of Kansas City
                  1. Locale, See attached OICD Standards
                  2. Physical Address
               1.  Birthdate
                  1. Data: Birthdate
                  2. Type: String
                  3. Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
               1. Employment Eligibility
                  1. Data: Employment Eligibility
                  2. Type: String
                  3. Description: Document and identifying numbers from the document proving eligibility to work in the US. Could be the following documents Social Security Card without employment restriction, U.S. Passport or Passport Card, Permanent Resident Card (i.e., Green Card), Foreign Passport with I-551 stamp MRIV, Employment Authorization Card, Form I-20 accompanied by Form I-94 or Form I-94A, Form DS-2019 accompanied by Form I-94 or Form I-94A, or Form I-94 or Form I-94A Arrival/Departure Record.
                  4. Data: Employment Eligibility Verification
                  5. Type: Boolean
                  6. Description: True if the End-User's employment eligibility has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that the End-User had documentation at the time the verification was performed. The means by which a employment eligibility is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating. 
            1. Claims Specifically for Liquor Permit
               1. Aged 18- 20 years
                  1. Data: Birthdate Verification
                  2. Type: Boolean
                  3. Description: True if End-User has aged 18 years, but less than 20 years, otherwise false. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged between 18-20 years. 
               1. Aged 21 years
                  1. Data: Birthdate Verification
                  2. Type: Boolean
                  3. Description: True if the End-User has aged 21+ years, otherwise False. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged 21 years.
               1. Dangerous Offender (need more guidance from the City on what that means)
                  1. Should replicate Felony Claims below
               1. Categorical Bar Felony (there are several felonies that trigger a categorical bar from ever receiving the permit, there would need to be a separate claim for each one: murder, voluntary manslaughter, forcible rape, forcible sodomy, kidnapping, false imprisonment, first degree child molestation, second degree child molestation, sexual abuse or an attempt to commit any of the preceding crimes)
                  1. Data: Felony
                  2. Type: Boolean
                  3. Description:  False if End-User’s felon status has been verified as non-felon, True if there End-User’s felon status is verified as felon; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felon status and the OP took affirmative measures to confirm the data. 
               1. Conditional Bar for Crimes Against a Person Felony (This felony is bar only for a certain period of time and only for felonies that are classified as crimes against a person, which would need further clarification)
                  1. Data: Felony Crime Against a Person
                  2. Type: Boolean
                  3. Description:  False if End-User’s felon status has been verified as a non felony crime against a person, True if there End-User’s felon status is verified as felony crime against a person; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm the data.
                  4. Data: Felony Crime Against a Person Conviction Date
                  5. Type: String
                  6. Description: End-User's conviction date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
                  7. Data: Felony Crime Against a Person Conviction Date Verification
                  8. Type: Boolean
                  9. Description: False if End-User’s felony crime against a person conviction date has been verified as longer than 8 years, True if there End-User’s felony crime against a person conviction date is within 8 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm that the user was convicted of a felony crime against a person offense listed above, less than 8 years for the date of application.
                  10. Data: Felony Crime Against a Person Release Date
                  11. Type: String
                  12. Description: End-User's release date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
                  13. Felony Crime Against a Person Release Date Verification
                  14. Type: Boolean
                  15. Description: False if End-User’s felony crime against a person release date has been verified as longer than 8 years ago, True if there End-User’s felony crime against a person release date is within 8 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm that the user was released from prison for one of the above felony crime against a person conviction, less than 8 years ago from the date of application.
               1. Conditional Bar for Drug Related Felonies (Here is the list provided in the application; involving the sale or possession of controlled substances or illegal drugs or narcotics, or intent to distribute controlled substances or illegal drugs or narcotics)
                  1. Data: Drug Related Felony
                  2. Type: Boolean
                  3. Description:  False if End-User’s felon status has been verified as non drug related felony, True if the End-User’s drug related felony status is verified; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug-related felony status and the OP took affirmative measures to confirm the data.
                  4. Data: Drug Related Felony Conviction Date
                  5. Type: String
                  6. Description: End-User's conviction date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
                  7. Data: Drug Related Felony Conviction Date Verification
                  8. Type: Boolean
                  9. Description: False if End-User’s Drug related drug related felony conviction date has been verified as longer than 4 years from the date of the application, True if there End-User’s drug related felony conviction date is within 4 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug related felony status and the OP took affirmative measures to confirm that the user was convicted of a felony offense listed above, less than 4 years from the date of the application.
                  10. Data: Felony Crime Against a Person Release Date
                  11. Type: String
                  12. Description: End-User's release date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
                  13. Felony Crime Against a Person Release Date Verification
                  14. Type: Boolean
                  15. Description: False if End-User’s drug related felony release date has been verified as longer than 4 years from the date of the application, True if there End-User’s drug related felony release date is within 4 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug related felony status and the OP took affirmative measures to confirm that the user was released from prison for one of the above drug related felony convictions, less than 4 years from the date of the application.
               1. Permit 
                  1. Data: Permit Number
                  2. Type: String
                  3. Description: The associated number within regulated industries. 
                  4. Data: Permit Status
                  5. Type: String
                  6. Description: 
                  7. Data: Permit Status
                  8. Type: Boolean
                  9. Description: True if status of the permit is current, false if the status of the permit is revoked. The means by which a permit status is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.