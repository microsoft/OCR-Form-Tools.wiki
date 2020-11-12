When creating a new project, you must choose to generate a new security token or specify an existing FoTT security token. Security tokens are used for encryption of your project's protected information and required to open it.

Your project's security token is identified by it's unique name. You can view your project's security token's name by going to Project Settings:
[[images/Project Settings Token Name.png]]

You can view all of your security tokens by going to Application Settings:
[[images/Application Settings Token.png]]


Security tokens are stored in your browser's local storage. You should manually save security tokens to another storage (e.g. a .txt file on your local file system) before clearing your browser's cache. Otherwise, you'll lose your security tokens and won't be able to open your projects. After clearing your browser's cache, you'll then need to manually re-add the saved security tokens through Application Settings

In order to open an existing project that was created using another browser, it's security token must first be added. [FoTT's project sharing feature](https://github.com/microsoft/OCR-Form-Tools/wiki#sharing-a-project) adds the shared project's security token to the new browser for you automatically and is the recommended way to share project's across browsers. You can also manually add the security token through Application Settings prior to opening the project.