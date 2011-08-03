This service provides access to an database implementation. Each implementation had its own [[DAO]] model, however they do need to respect [[DAO]] interfaces located in `com.l2jserver.db.dao`. There can be several service implementation, but only one of them can be active at an given time.

The service does not directly provide much functionality most of its operations are done trough an [[DAO]]. Each service implementation provides an custom interface that is used to link DAO-Service. See implementation specific documentation for more information.

# Official implementations
* [[JDBCDatabaseService]] **Default**