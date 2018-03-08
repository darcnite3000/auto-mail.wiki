`lib/emails.js` is the email building script it only exports the root `emails` function.
See the [Type Explanation](https://github.com/darcnite3000/auto-mail/wiki/Type-Explanation) for the descriptions of the types used here 

#### emails
`emails(ConfigObject): []EmailObject`

builds a list of email outputs using both the `build`s and the `versions` to be saved however is needed, giving the name, and path to the mailer.
`rootFolder` `version` and `templateEmail` are all added in the email build process.
the `options` for each build are merged with the default values from the `ConfigObject`s `default`