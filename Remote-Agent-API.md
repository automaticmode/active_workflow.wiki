# Remote Agent API - Creating Your Own ActiveWorkflow Agents

You can create your own custom agents using ActiveWorkflow's Remote Agent API. "Remote" in this context means that **agents run in separate processes** from ActiveWorkflow itself. Communication between agents and ActiveWorkflow takes place via HTTP. Each agent is effectively an HTTP server which ActiveWorkflow connects to and interacts with via the protocol described below.

Table of Contents:
* [Deployment](#deployment)
* [Protocol](#protocol)
  * [The `register` method](#the-register-method)
  * [The `receive` method](#the-receive-method)
  * [The `check` method](#the-check-method)
* [Example Agent](#example-agent)

![Remote Agents diagram](https://raw.githubusercontent.com/automaticmode/active_workflow/master/docs/media/remote-agents-diagram.svg "Remote Agents")

## Deployment

The flexibility to implement remote agents using any technology stack you wish also has a cost,
which is that of deploying and running the agents. Each agent has to expose a single endpoint.
ActiveWorkflow **will not** restart or interfere with your agents' process (or container)
in any way. We suggest that you use a supervisor (e.g., systemd) of your choice, or functionality
provided by docker and its orchestration solutions. In the near future we intend to provide some
guidelines and examples for the most common deployment scenarios, please stay tuned.

To inform ActiveWorkflow about an agent you have to set an environment variable pointing to the URL of the agent:

```sh
REMOTE_AGENT_URL=https://localhost:4567/agent_path
```

You can configure multiple agents by setting multiple environment variables with postfixed incremental numbering:

```sh
REMOTE_AGENT_URL_2=https://otherhost:80/another_agent
```

> ⚠️ Currently there is no authorisation support when connecting to remote agents, please ensure URLs are not publicly accessible.

## Protocol

ActiveWorkflow talks to an agent using the HTTP protocol and all the contents (both
requests and responses) are in JSON. Although all communication happens using a
single endpoint, an agent has to implement and handle three "methods":
[`register`](#the-register-method), [`receive`](#the-receive-method), and [`check`](#the-check-method).
All requests have the following structure:

```js
{
  "method": method,
  "params": params
}
```

Where `method` is the name of the method, `params` is a JSON object (key/value pairs) that holds all the parameters to the `method` call.

A response from the agent should have the following structure:

```js
{
  "result": result
}
```

Where `result` is a JSON object (key/value pairs).

> ⚠️ Additional fields may be present in the request's JSON object, please
> only use the ones described in this document. Any additional fields are not
> guaranteed to exist or to have any fixed meaning.

There are three methods an agent has to implement

### The `register` method

This method is used by ActiveWorkflow to retrieve an agent's metadata. It is invoked once, when ActiveWorkflow starts.

This method doesn't use any parameters.

Example request:

```js
{
  "method": "register",
  "params": {}
}
```

An agent has to respond with the metadata describing it.

Example response:

```js
{
  "result": {
    "name": "MyAgent",
    "display_name": "My Agent",
    "description": "My First Agent",
    "default_options": { "option": "value" }
  }
}
```

Where:

- `name`: the name of an agent to be used in the agent type registry. It must be a
  unique identifier written in CamelCase;
- `display_name`: the name of an agent to be used for UI purposes;
- `description`: the (Markdown) description of an agent. It should include
   an introduction and usage information, including a description of all
   configuration options;
- `default_options`: the default options that a user can use as a starting
   point when configuring an agent; this is an object (key/value collection).

### The `receive` method

This is the method that ActiveWorkflow calls when an agent has to process a
message. The contents of the message are in the `payload` field. Additionally
ActiveWorkflow submits all the configuration, memory (state), and user
credentials that an agent may need.

> ⚠️ Agents in ActiveWorkflow are **state-full entities**, but your agent
> implementation (`receive` and `check` methods) **should be completely state-less**.
> All the _necessary_ "state" is passed in as parameters. Your agent
> implementation should not store any data except in third party systems if that
> is the intended behaviour of an agent (i.e. an ElasticSearch agent may store
> messages in an ElasticSearch instance, but even then the URL to that instance
> should come from parameters). Agents can do some caching, but it should be done
> very carefully, the agent ID is not in the parameters and you can't be sure if the
> same agent instance will be scheduled next time).

Example request:

```js
{
  "method": "receive",
  "params": {
    "message": {
      "payload": { "a": 1, "b": 2 }
    },
    "options": {
      "option": "value",
      "email_credential": "admin_email"
    },
    "memory": {
      "key": "value"
    },
    "credentials": [
      { "name": "admin_email", "value": "x@example.com" }
    ]
  }
}
```

Where:

- `message`: the message object that an agent has to process, it must include a `payload` object;

- `options`: the configuration options for an agent, this is an object;

- `memory`: the memory (state) of an agent, can be updated by an agent;

- `credentials`: an array of user credentials; these are key/value pairs of
  strings that the user sets to be used by an agent. Presence of any hard-coded
  credentials should not be expected. Credential data should be only used if
  explicitly configured by the user, like in the example above
  where the `email_credential` option explicitly refers to the `admin_email` credential.

An agent should respond with the response that includes new messages emitted, log
entries, error log entries and updated memory.

Example response:

```js
{
  "result": {
    "errors": [
      "Something failed",
      "Something more failed"
    ],
    "logs": [
      "Something happened",
      "Something else happened"
    ],
    "memory": {
      "key": "new value"
    },
    "messages": [
      {
        "a": 5
      },
      {
        "a": 6
      }
    ]
  }
}
```

Where:

- `errors`: optional, an array of error strings if errors occurred during execution;

- `logs`: optional, an array of strings to log, for debugging/info purposes;

- `memory`: optional, new content of the memory for an agent, old memory
  content will be **replaced** with the new content;

- `messages`: optional, an array of message payloads; each payload must be an
  object. In the example there are two messages emitted.


### The `check` method

The `check` method is very much like the `receive` method, but is called on schedule
(set by the user) and has no message to process. It should be used when you want
your agent to perform some side effect and (optionally) to get some data from an 
external service. For example, to check an email Inbox and emit the number of unread messages.

Everything else is exactly like in the `receive` method. The `check` method can
emit messages, write logs and errors, and update memory.

> ⚠️ Agents in ActiveWorkflow are **state-full entities**, but your agent
> implementation (`receive` and `check` methods) **should be completely state-less**.
> All the _necessary_ "state" is passed in as parameters. Your agent
> implementation should not store any data except in third party systems if that
> is the intended behaviour of an agent (i.e. an ElasticSearch agent may store
> messages in an ElasticSearch instance, but even then the URL to that instance
> should come from parameters). Agents can do some caching, but it should be done
> very carefully, the agent ID is not in the parameters and you can't be sure if the
> same agent instance will be scheduled next time).

Example request:

```js
{
  "method": "check",
  "params": {
    "message": null,
    "options": {
      "option": "value"
    },
    "memory": {
      "key": "value"
    },
    "credentials": {
      "email": "x@example.com"
    }
  }
}
```


Example response:

```js
{
  "result": {
    "errors": [
      "Something failed",
      "Something more failed"
    ],
    "logs": [
      "Something happened",
      "Something else happened"
    ],
    "memory": {
      "key": "new value"
    },
    "messages": [
      {
        "a": 5
      },
      {
        "a": 6
      }
    ]
  }
}
```

Where:

- `errors`: optional, an array of error strings if errors occurred during execution;

- `logs`: optional, an array of strings to log, for debugging/info purposes;

- `memory`: optional, new content of the memory for an agent, old memory
  content will be **replaced** with the new content;

- `messages`: optional, an array of message payloads; each payload must be an
  object. In the example there are two messages emitted.

## Example Agent

We have an [example remote agent written in Python](https://github.com/automaticmode/aw_python_sample_agent) which you might hopefully find useful as a reference.

---

Next: [The REST API - How to Query and Control Your Agents and Workflows Programmatically](https://github.com/automaticmode/active_workflow/wiki/REST-API)