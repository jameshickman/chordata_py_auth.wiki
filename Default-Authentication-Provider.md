# Default Authentication Provider

This Chordata App provides user authentication and accounting. The default implementation creates a set of account tables in the current database with a default set of user roles. An optional implementation is provided to use an LDAP directory server. Alternate back-end implementations are enabled using the dependency override mechanism.