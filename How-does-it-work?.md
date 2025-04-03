This page provides an overview of how this extension works. 

> [!NOTE]
> TL;DR - There are two methods. One works only at the front end - injecting UI elements, and manipulating existing ones. Second method issues API calls to AGIL Time's backend to save data. 

### In what environment does it run?
- This app is written to run as a Chrome extension.
- However, unlike regular extensions, it isn't available in the Chrome webstore. 
- Instead, it has to be installed as an "unpacked" extension by downloading the code. See the [README](https://github.com/meesha01/AGIL-Plus-Plus/blob/main/README.md#installation) for more information.

### Method 1 - UI Manipulation
This method essentially mimics the user. That is, it changes the form fields and presses buttons like a user would.

1. The extension has [content scripts](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts) that run alongside the AGILTime website.
2. The scripts scan the website and wait for certain UI elements to be loaded. 
3. When they are loaded, this triggers new UI elements (buttons, text-input, dropdown) to be added to the page.
4. When the user interacts with the new elements, depending on the interaction, the existing input fields are changed. 

#### Example - Project Templates
The [Project Templates feature](https://github.com/meesha01/AGIL-Plus-Plus/wiki#create-and-fetch-templates) is built entirely using Content Scripts and UI manipulation

1. When the AGILTime website is loaded, the extension is activated.
2. [ui-injector.js](https://github.com/meesha01/AGIL-Plus-Plus/blob/main/scripts/ui-injector.js) is a content script that waits for the Project section to load:

    <img src="https://github.com/user-attachments/assets/6cdb75d1-878b-4028-9be9-5f04bfb76d3d" width=400/> 

3. When this section loads, the UI elements required for Saving and fetching templates are injected:

    <img src="https://github.com/user-attachments/assets/d968e6c2-2184-421f-8404-5623859783a4" width=400/>

4. Manipulate existing fields:
    1. When the user saves a Template, the values of the existing field are saved locally under the specified name.
    2. When the user selects a Template, the existing fields are populated with the information saved previously:

    - <img src="https://github.com/user-attachments/assets/e3c852b8-9e80-4287-8de4-70f7c6e98f39" width=400/>

5. The user saves the Project time as they normally would.

### Method 2 - API Calls
> [!NOTE]
> This method/feature is only available since release 1.1 and is experimental.

There is only so far you can get by simply manipulating the UI. 
What if you want to save the Presence time for the whole week? That will require a large number of steps via the UI.
Not to mention, any updates to the AGILTime UI has the potential to break the feature.

Directly making API calls to the backend solves this problem, and opens up a whole array of new possibilities.

Here's how it works:
1. The first 3 steps remain the same here. Some UI elements still need to be injected, in order to know what the user wants to do.
2. However, instead of changing the UI, the extension now makes API calls to the AGILTime backend.
3. These calls are constructed by observing the network traffic from the AGILTime website using Chrome's Dev tools. So, they are the same calls that are made by AGILTime's front end.
4. How are the calls authenticated?
    - Content scripts run in the same environment as the webpage itself.
    - Hence, they have access to the cookies saved by the website.
    - These cookies are included with each request, thereby authenticating the user.