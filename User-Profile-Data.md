# route('/fetchUserProfile/<userID>', methods=['GET'])
## get_userProfile(userID)
### Synopsis:
With userID of the profile, it returns the full information (which is documented as "UnspecifiedObject" in UserProfile.spec).

### Reference docs:

https://github.com/kbase/user_profile/blob/master/UserProfile.spec

### API calls:

1. POST request to user profile rpc

### Parameters:

- user id (string) in path

### Data wrangling:

- user profile service does not return keys that does not contain matching value. Add them on so that browser script does not require to check if it is 'undefined".

### Response:

```json
{
  "version": "1.1",
  "result": [
    [
      {
        "user": {
          "username": "maruthecat",
          "realname": "Maru The Cat"
        },
        "profile": {
          "metadata":
            {
              "createdBy": "userprofile_ui_service",
              "created": "2018-12-11T22:16:45.905Z"
            },
          "preferences": {},
          "userdata":
            {
              "organization": "Lawrence Berkeley National Laboratory (LBNL)",
              "department": "Dog wrangling",
              "city": "Berkeley",
              "state": "California",
              "postalCode": "94720",
              "country": "United States",
              "affiliations": [
                {
                  "title": "Cat herder",
                  "organization": "Western Mountain Sports",
                  "started": "1969",
                  "ended": "Present"
                },
                {
                  "title": "Cat nip tester",
                  "organization": "Chillmix",
                  "started": "1969","ended": "1973"
                }
              ],
              "researchStatement": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec non eleifend tortor. Curabitur finibus pulvinar orci, at vulputate leo. Phasellus pretium lectus non magna tempus, sed vehicula justo porttitor.",
              "jobTitle": "Other",
              "jobTitleOther": "Front end dev",
              "researchInterests": [
                "Genome Annotation","Genome Assembly","Microbial Communities","Comparative Genomics","Expression","Metabolic Modeling","Read Processing","Sequence Analysis","Utilities","Other"
              ],
              "fundingSource": "DOE National Nuclear Security Administration (NNSA)",
              "gravatarDefault": "mm"},
              "synced": {"gravatarHash": "4210d8e14db97e647b8cedc9fa3c4119"},
              "plugins": {
          "data-search": {
            "settings": {
              "history": {
                "search": {
                  "history": [],
                    "time": {
                      "$numberLong": "1546649250079"
                    }
                  }
                }
              }
            }
          }
        }
      }
    ]
  ]
}
```