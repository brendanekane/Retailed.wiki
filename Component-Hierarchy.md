**Component Hierarchy**

**General**
* App
  * Navbar
  * Homepage
  * Footer

**Session/New User**
* Session Form Container
  * Session Form
    * username input
    * password input
    * login/sign up button (sign up requires no more information than session and uses the same modal)

**Profile**
* Navbar
* Account Container
  * User Container
    * avatar
    * user info container
      * feedback
      * username
      * bought and sold total
  * Sections Container (toggle which renders what is in the display container)
    * messages
    * my items
    * transactions
    * settings
  * Display Container
    * messages container (actual messaging is a bonus feature)
      * buy messages
      * sell messages
    * Items Container
      * Details Container
        * measurements
        * location
        * social media links
      * items for sale
    * Transactions Container
      * Purchases
      * Sales
    * Settings Container
      * Edit Info Container
        * name input
        * email input
        * location input
        * weight input
        * height input
    * Notifications Container
      * offers/messages
      * price drops
      * dry clean only updates