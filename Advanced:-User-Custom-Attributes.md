# User Custom Attributes
(Optional) User Attributes can be provided to the BoardActive Platform using the /me PUT endpoint. [See More](https://github.com/BoardActive/BAKit-Android/wiki/API:-Endpoints)

When sending the /me request you can add custom attributes as below. Please note is you do not add any custom attributes nothing will change in the database. If you provide custom attribute it will update only the ones you include. IMPORTANT!- If you include any custom attributes which are blank or null it will overwrite the database. Please do not include any blank or null stock attributes. 

```javascript
{
  email: string,
  deviceOS: string,
  deviceOSVersion: string;,
  attributes: {
    stock: {
      name: string,
      avatarUrl: string,
      dateBorn: string,
      email: string,
      phone: string,
      gender: string,
      locationPermission: string,
      notificationPermission: string,
      facebookUrl: string,
      twitterUrl: string,
      linkedInUrl: string,
      instagramUrl: string,
    },
    custom {
      customAttribute1: string,
      customAttribute2: string,
      customAttribute3: string,
      customAttribute4: string,
    }
  }
}

```

