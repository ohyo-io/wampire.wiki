# API Reference
[![GoDoc](https://godoc.org/github.com/ohyo-io/wampire?status.svg)](https://godoc.org/github.com/ohyo-io/wampire#Authorizer)

# Creating authenticators for the wampire router
_coming soon_

# Using the Authorizer to Intercept Messages

Since the Authorizer accesses both the session and the message through a pointer, the authorizer can alter the content of both the session and the message.  This allows the authorizer to also work as an interceptor of messages to change their content or change the sending session based on the intercepted message.

This can be useful for extending the router functionality in ways that are outside the scope of the WAMP protocol.