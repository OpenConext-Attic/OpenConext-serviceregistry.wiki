```php
if (isset($attributes) and ($attributes !== FALSE)) {
    if (!empty($attributes['urn:mace:dir:attribute-def:uid'][0])) {
            $subjectId = $attributes['urn:mace:dir:attribute-def:uid'][0];
    }
}
```