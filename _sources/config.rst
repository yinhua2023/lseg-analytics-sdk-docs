Configuration
=============

Configuration is done via environment variables, which can be set in any of the following ways:

- Any way your OS can do it:
    - Global settings
    - Shell configuration
    - Prepending script with variables settings
- Python's `os.environ <https://docs.python.org/3/library/os.html#os.environ>`_ object

Order of precedence
-------------------

If a mixture of methods is used, the following order of precedence is followed. From most important to least important:

1. App.environment
2. os environment


Configuration variables
-----------------------

LSEG Analytics PING authentication settings
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

User needs to be authenticated and authorized to access LSEG data via SDK.
SDK supports 3 authentication options, each uses different environment variable names. User can choose any one of them to configure the settings.

**Machine account AuthN/AuthZ**

This option leverages the standard OAuth2 Client Credential Flow, so user needs to provide the client id, client secret and an optional API scope.

- ``LSEG_ANALYTICS_AUTH_CLIENT_ID`` - The service Id associated with the service account registered in the authentication server of the LSEG Platform.
- ``LSEG_ANALYTICS_AUTH_CLIENT_SECRET`` - The password associated with the service account.
- ``LSEG_ANALYTICS_AUTH_SCOPES`` - Scopes required for authorization. The default is lfa.

For a complete example, see :doc:`auth-notebooks/auth_with_service_account`.

**User account AuthN/AuthZ**

This option leverages the standard OAuth2 Code Grant + PKCE Flow, this flow requires an interactive login, SDK will pop up a browser window for user to input their user id and secret.

- ``LSEG_ANALYTICS_AUTH_USE_USER_ACCOUNT`` - If client wants to use user account to send requests, must set this parameter to True.
- ``LSEG_ANALYTICS_AUTH_SCOPES`` - Scopes required for authorization. The default is lfa.

For a complete example, see :doc:`auth-notebooks/auth_with_user_account`.

By default, each process that calls the SDK will trigger a separate interactive user authentication. To avoid multiple logins when running concurrent processes, you can use a proxy server to centralize authentication and token management. For a complete example, see :doc:`auth-notebooks/auth_with_proxy_server`.


**User Provided Token**

Client can pass an authorization bearer token for Authentication instead of relying on SDK to generate the token.
This can be done by calling method lseg_analytics.core.sdk_session.SDKSession.set_token.

- ``LSEG_ANALYTICS_PROXY_DISABLED`` - Specifies whether the LSEG Analytics proxy is disabled. If client uses a user-provided token, always set this environment variable to True.

For a complete example, see :doc:`auth-notebooks/auth_with_user_provided_token`.


**NOTE:** If machine account environment parameters have been set, SDK will prioritize using the machine account, regardless of whether you have set other parameters.
   