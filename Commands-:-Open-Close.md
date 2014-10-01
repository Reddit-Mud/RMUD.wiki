### Open Close Commands

Open command syntax: OPEN [OBJECT]  
Close command syntax: CLOSE [OBJECT]  

This command works on any object that implements OpenableRules. 

```
public interface OpenableRules
	{
		bool Open { get; }
		CheckRule CanOpen(Actor Actor);
		CheckRule CanClose(Actor Actor);
		RuleHandlerFollowUp HandleOpen(Actor Actor);
		RuleHandlerFollowUp HandleClose(Actor Actor);
	}
```


