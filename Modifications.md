You can create modifications for RAJJ. Modifications mainly add new commands, or functionality.

To create a new modification, simply make a class implementing the `IBaseMod` interface.

`public void init()` is called BEFORE the processing begins. This is where you will begin registering your new commands. `init()` will only be called if the mod was registered via `RAJJ.registerMod(IBaseMod mod)`.
`public String getName()` is internally used by `RAJJ` to get the name of the mod to register it correctly. It should output the name of your modification. If this returns null, the mod will throw an exception.

Example :

	public class MyMod implements IBaseMod {
		public void init() {
			System.out.println("foobar");
		}
		
		public String getName() {
			return "mymod";	
		}
	}