```php
if (isset($attributes) and ($attributes !== FALSE)) {
 
    $requiredAttributes = array(
            'urn:mace:dir:attribute-def:uid',
            'urn:mace:dir:attribute-def:eduPersonPrincipalName',
            'urn:mace:terena.org:attribute-def:schacHomeOrganization',
            'urn:mace:terena.org:attribute-def:schacPersonalUniqueCode'
            );
 
    foreach($attributes as $k => $v) {
        if(!in_array($k, $requiredAttributes)) {
            unset($attributes[$k]);
        }
    }
}
```