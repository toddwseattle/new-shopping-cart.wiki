This is the architecture for the shopping cart app:
![Product Architecture Diagram](https://github.com/toddwseattle/new-shopping-cart/wiki//images/Shopping-Cart-Example-Architecture.png)

| Item                                               | Description                                                                                                                                  |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Description of Client / User Interface Environment | A reactJS App using the material-UI library and styles for components.  It also uses the firebase JS sdk for auth and the firestore database |
| Local Data Requirements                            | No local data requirements.  things are loaded into memory                                                                                   |
| Communication between client and web server        | Web sockets using the firebase JS sdk                                                                                                        |
| Web server environment / language                  | We use firebase hosting, firebase authentication services, and the firestore database service.  No other code                                |
| Data Requirements                                  | the firestore data service, with two main collections:  Products and Users.                                                                  |
| 3rd Party APIs or web services uses                | firebase sdk                                                                                                                                 |
