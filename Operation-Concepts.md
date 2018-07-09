# Authentication

## Router Authentication
To authenticate Routers to Clients, deployments MUST run TLS and Clients MUST verify the Router server certificate presented.  
See [Router Authentication](http://wamp-proto.org/static/rfc/draft-oberstet-hybi-crossbar-wamp.html#router-authentication) 
in the WAMP specification.

## Client Authentication
[Client Authentication](http://wamp-proto.org/static/rfc/draft-oberstet-hybi-crossbar-wamp.html#authentication) is 
described in the WAMP specification.  Wampire defines a general client authentication interface and challenge-response 
interface, which allows developers to build any necessary authentication mechanisms, and for wampire to use then 
through these [interfaces](https://godoc.org/github.com/ohyo-io/wampire/auth).

# Authorization

When a client attempts to preform an action (call, register, join, publish), 
the WAMP router determines if the client is authorized to perform that action. 
Wampire provides an [authorization interface](https://github.com/ohyo-io/wampire/blob/master/authorizer.go), 
that if supplied by the router implementation,  allows inspection of any client message and client session 
information to determine if the action is allowed.  The authorization interface can also be used to intercept 
and modify client messages and session information.

# Roles and Features

## Wampire Router

The wampire router implements both the `broker` and `dealer` roles.  
The broker handles PubSub messages and the dealer handles routed RPC.

### Broker

The router advertises the following feature support for its `broker` role:

- `subscriber_blackwhite_listing`
- `pattern_based_subscription`
- `publisher_exclusion`
- `publisher_identification`
- `subscription_meta_api`

### Dealer

The router advertises the following feature support for its `dealer` role:

- `call_canceling`
- `call_timeout`
- `caller_identification`
- `pattern_based_registration`
- `prosgressive_call_results`
- `shared_registration`
- `registration_meta_api`

## Wampire Client

The wampire client supports all of the following roles with the features listed for each role.  
The client API allows any subset of roles and features to advertised to the router, but all are advertised by default:

- `subscriber`
  - `pattern_based_subscription`
  - `publisher_identification`

- `publisher`
  - `subscriber_blackwhite_listing`
  - `publisher_exclusion`

- `caller`
  - `call_canceling`
  - `call_timeout`
  - `caller_identification`

- `callee`
  - `pattern_based_registration`
  - `shared_registration`
  - `call_canceling`
  - `call_timeout`
  - `caller_identification`
  - `progressive_call_results`
