OpenConext offers the ability to mark certain users as guests.  Marking a user as guest means that he is not part of the OpenConext provider's community.  Typically, universities and research facilities are members of this community whereas Google, Twitter or Facebook are not.  An IdP can also contain a hybrid situation whereby some users are considered part of the community and others are considered guests.  Services can use the guest attribute to offer guests a different set of functionality then members.

The above means that from an OpenConext point of view, users are either a member of it's community or a guest. When a new IdP is added to OpenConext, the default behavior is to consider all users from this IdP as guests. If you want to modify this default behavior, you need to configure the IdP's `coin:guest_qualifier` parameter in ServiceRegistry.

## How to mark users as guests
When configuring an IdP in the ServiceRegistry you can set the following parameter for this IdP:
`coin:guest_qualifier`

The allowed values for this parameter are:

* `All`- (default value if not set) All of the users from this IdP will be marked as guests
* `None`- None of the users from this IdP will be marked as guests. All will be considered members.
* `Some`- Some of the users from this IdP will be marked as members, others as guests. When the IdP provides the attribute `urn:oid:1.3.6.1.4.1.1076.20.100.10.10.1` (surfPersonAffiliation) with value member then OpenConext considers it a member. This behaviour can be customized in [AddMissingAttributes.php](https://github.com/OpenConext/OpenConext-engineblock/blob/a770107d12f36624fa274672beb25d5bf59aa6e2/library/EngineBlock/Corto/Filter/Command/AddMissingAttributes.php).

## Using guest or member state in an SP

OpenConext only sets a specific attribute/value when the user is a member of the OpenConext provider's community. A user considered a guest lacks this attribute/value. When the user is a member, the following attribute (name and OID) will be set:

* `urn:mace:dir:attribute-def:isMemberOf`
* `urn:oid:1.3.6.1.4.1.5923.1.5.1.1`

The value of this attribute will contain:

urn:collab:org:surf.nl

A different value can be set in [AddMissingAttributes.php](https://github.com/OpenConext/OpenConext-engineblock/blob/a770107d12f36624fa274672beb25d5bf59aa6e2/library/EngineBlock/Corto/Filter/Command/AddMissingAttributes.php). 

So, an SP can offer different functionality based on the above attribute it receives from OpenConext.

> Note that the isMemberOf attribute is multi-valued so it can contain other memberships as well (for example of a Collaborative Organization).
 