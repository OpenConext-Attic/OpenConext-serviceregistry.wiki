```php
// Restore the NameID that was used in the response by the IdP.
// See: https://jira.surfconext.nl/jira/browse/BACKLOG-636
 
$response['__']['CustomNameId'] = $response['__']['OriginalResponse']['__']['OriginalNameId'];
```