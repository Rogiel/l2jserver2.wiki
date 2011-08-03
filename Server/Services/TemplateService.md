Service that loads [[L2Character]], [[NPC]], [[Item]] and [[Skill]] [[template]]s. The service on startup, loads from files or from the database the data and parses them into `com.l2jserver.model.template` classes. Once they are loaded, templates can be retrieved using any [[TemplateID]] object created from a [[TemplateIDProvider]].

# Official implementations
* [[XMLTemplateService]] **Default**