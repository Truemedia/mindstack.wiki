# Creating a skillset

## Prerequisites
You will need a functioning Lowbot instance on your development machine using another adapter, to confirm that you have a bot instance ready to attach the adapter you are developing to.

Also you will need a new git repo setup with the naming scheme being **lowbot**-<adapter> (eg [lowbot-discord](https://www.npmjs.com/package/lowbot-discord))

Finally you will need some development knowledge or documentation of the service you are planning to integrate with (if supported).

## Boilerplate
You can generate boilerplate code for an adapter by using the [[Official generator]]. This will be enough to get you started on writing your own code.

## Tags
Make sure to include the following tags (if your skillset is [public](https://www.npmjs.com/search?q=lowbot%20skillset)) under the **keywords** section of your **package.json**:

- lowbot
- skillset

Example
```json
"keywords": [
    "lowbot",
    "skillset"
  ],
```