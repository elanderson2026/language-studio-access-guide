# Accessing Azure AI Language Studio

## 1. Create an organizational sign-in
1. Sign in to the Azure portal at https://portal.azure.com.
2. Open Microsoft Entra ID and select your existing directory.
3. Open Users → New user → Create new user.
4. Enter a username, such as language-lab, and select your directory’s domain.
5. Enter a display name, such as Language Lab.
6. Keep the account enabled and use an automatically generated temporary password.
7. Select Review + create, then Create.

This creates a user in your existing directory—not a new directory or subscription. An administrator may need to complete these steps.

## 2. Give the user access to the Language resource
1. Open your existing Azure Language resource.
2. Select Access control (IAM).
3. Select Add → Add role assignment.
4. Search for and select Cognitive Services User.
5. Click Next, then Select members.
6. Find and select the new organizational user.
7. Select Review + assign and finish the assignment.

## 3. Sign in to Language Studio
1. Open https://language.cognitive.azure.com.
2. Sign in with the new organizational account.
3. Change the temporary password when prompted.
4. Set up Microsoft Authenticator if prompted.

## 4. Select your Azure resource
In the Select an Azure resource window:
1. Select your Azure directory.
2. Select your Azure subscription.
3. Choose Language as the resource type.
4. Select your existing Language resource.
5. Click Done.

The Language Studio home page opens.

## Security
Never upload passwords, subscription keys, verification codes, or recovery codes to GitHub.
