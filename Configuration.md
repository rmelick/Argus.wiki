### Configuring Argus

Argus is built using a lot of different services. Some services have more than one implementation. We have made the configuration dynamic, in the sense that switching over from one implementation of a service to another does not require rebuilding the source.

- On system startup, Argus loads configuration properties from files specified by the following 2 properties (passed as VM arguments). None of them are required. If both of them are skipped, then the default configuration will be used:
  * argus.config.private.location
  * argus.config.public.location
- Properties from public location override the properties from private location.
- Argus properties are broken down into 2 parts:
  * Root-level properties: These properties specify the concrete implementations that Argus services should be configured to use along with a file containing the respective service-level properties. They also specify certain properties that are common to all services. 
  * Service-level properties: These are service specific properties. All these can either be clubbed into a single file which can then be referenced in the root properties or there can one file for each different service. We use the later approach for clarity purposes. 

##### Root-level properties: 
| Name | Description | Default Value |
| --- | ------------------------------ | --- |
| *system.property.build* | System build number. | XXXX-XX |
| *system.property.version* | System version. | X.X |
| *system.property.log.level* | Logging level for emitting logs in the system. Options available are: TRACE, DEBUG, INFO, WARN, ERROR | INFO |
| *system.property.admin.email* | This is admin email. All admin related emails will be sent to this address. | someone@mycompany.com |
| *system.property.mail.enabled* | This determines whether mails should be sent out from the system or not. May want to turn this off for test/development purposes. | false |
| *system.property.goc.enabled* | Some description | false |
| *system.property.client.threads* |  | 2 |
| *system.property.client.connect.timeout* |  | 10000 |
| *service.binding.cache* | The concrete implementation to bind to the cache service. Option available are: NoOperationCacheService, RedisCacheService | `com.salesforce.dva.argus.service.cache.NoOperationCacheService` |
| *service.config.cache* |  | cache.properties |
| *service.binding.mq* | The concrete implementation to bind to the internal messaging service. | `com.salesforce.dva.argus.service.mq.kafka.KafkaMessageService` |
| *service.config.mq* |  | mq.properties |
| *service.binding.alert* | The concrete implementation to bind to the alert service. | `com.salesforce.dva.argus.service.alert.DefaultAlertService` |
| *service.config.alert* |  | argus.properties |
| *service.binding.scheduling* | The concrete implementation to bind to the scheduling service. | `com.salesforce.dva.argus.service.schedule.DefaultSchedulingService` |
| *service.config.scheduling* | | argus.properties
| *service.binding.mail* | The concrete implementation to bind to the mail service. | `com.salesforce.dva.argus.service.mail.DefaultMailService`
| *service.config.mail* | | argus.properties
| *service.binding.auth* | The concrete implementation to bind to the authentication service. Options available are: LDAPAuthService, NoAuthService | `com.salesforce.dva.argus.service.auth.LDAPAuthService`
| *service.config.auth* | | argus.properties
| *service.binding.schema* | The concrete implementation to bind to the schema service. Options available are: HbaseSchemaService, AsyncHbaseSchemaService | `com.salesforce.dva.argus.service.schema.HbaseSchemaService`
| *service.config.schema | | argus.properties |
| *service.binding.tsdb* | The concrete implementation to bind to the TSDB service. Options available are: DefaultTSDBService, CachedTSDBService | `com.salesforce.dva.argus.service.tsdb.DefaultTSDBService`
| *service.config.tsdb* | | argus.properties

##### Service-level properties: 

