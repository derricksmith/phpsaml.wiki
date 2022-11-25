# Main Configuration

Enter settings on the Plugin Page

## Plugin Enforced
Force SSO login or allow visitors to login using internal GLPI authentication (useful for testing).

## Strict
PHPSAML setting rejects unsigned or unencrypted messages and follows SAML standard strictly
> If 'strict' is True, then the PHP Toolkit will reject unsigned or unencrypted messages if it expects them to be signed or encrypted. Also it will reject the messages if the SAML standard is not strictly followed: Destination, NameId, Conditions ... are validated too. [Read More](https://github.com/onelogin/php-saml)

## Debug
Logs to the GLPI PHP log

## Just In Time (JIT) Provisioning
Just in Time Provisioning adds the authenticated user to GLPI if it does not already exist

## SP Certificate
Your webserver certificate.  This field is only required if using Strict mode.

## SP Certificate Key 
Your webserver certificate private key.  This field is only required if using Strict mode.

## NameID 
NameID format required by your IdP

![GLPI Settings Page](https://derrick-smith.com/wp-content/uploads/2020/10/Settings.png)

## Name ID requirement
You can change the NameID that is sent from PHPSAML to the IdP or leave as unspecified.  Unspecified will work in most cases but some IdPs expect a specific NameID format.  Sending an incorrect NameID claim will result in a SAML Response error.

## Single Logout?
![Azure AD Single Logout](https://derrick-smith.com/wp-content/uploads/2022/11/logout.png)

# Azure AD
1. Create a new enterprise application
2. Enable SAML Authentication
3. Configuration
* Entity ID = {Your GLPI web server base URL}
* Reply URL (Assertion Consumer Service URL) = {Your GLPI web server base URL}/plugins/phpsaml/front/acs.php

For Azure AD, the following NameID configuration is correct.  You could also use user.mail as the Source Attribute.
![Azure AD NameID](https://derrick-smith.com/wp-content/uploads/2021/03/PHPSAML-nameid.png)

## Where to find IdP settings required for GLPI?
![Azure AD Configuration](https://derrick-smith.com/wp-content/uploads/2020/10/Azure-Configuration.png)