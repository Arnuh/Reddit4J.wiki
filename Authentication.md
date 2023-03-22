# Authentication
To authenticate with Reddit, you are going to need the following
- Reddit account username that has been authorized to use your app (if you created your app, then you are one by default)
- Reddit account password
- Reddit App ID
- Reddit App Secret

# Personal application (with user)

## 0. TL;DR
```java
PersonalUseScript personalUseScript = new PersonalUseScript("Client ID", "Client Secret");
UserAgent userAgent = new UserAgent("App Name", "1.0", "Your Name");
Credentials credentials = new Credentials("Username", "Password");

ScriptClientConfig config = new ScriptClientConfig(personalUseScript, userAgent, credentials);

RedditUserClient client = new RedditUserClient(config);
```

## 1. Building a Personal Use Script 
Used for script reddit applications.
```java
PersonalUseScript personalUseScript = new PersonalUseScript("Client ID", "Client Secret");
```

## 2. Building a User Agent
Reddit will heavily restrict any generic User-Agent as they want to know what apps are doing what. Here is an example of a user agent being built.
```java
UserAgent userAgent = new UserAgent("App Name", "1.0", "Your Name");
```

## Optional 3. Specifying Credentials
If you are interested in doing actions as a specific Reddit User you will need to specify the credentials of such user.
```java
Credentials credentials = new Credentials("Username", "Password");
```

## 4. Creating a Userless Reddit Client
Then you will want to create the Client Config and Reddit Client
```java
ScriptClientConfig config = new ScriptClientConfig(personalUseScript, userAgent);
RedditClient client = new RedditClient(config);
```

## 4.1. Creating a User Reddit Client
Then you will want to create the Client Config and Reddit Client
```java
ScriptClientConfig config = new ScriptClientConfig(personalUseScript, userAgent, credentials);
RedditUserClient client = new RedditUserClient(config);
```

## Validating Client Config
If you are interested in making sure the Client Config is valid before the first request, you can do a validation check which will request an access token.
```java
config.validate();
```

Now you are ready! You can check `RedditClient` and `RedditUserClient` to see what endpoints are currently accessible.