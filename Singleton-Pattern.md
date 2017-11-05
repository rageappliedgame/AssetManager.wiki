# Singleton Pattern for C#

The following one (Also the pattern used in the Assetmanager) is preferred as it supports a wide range of .Net versions.

(see [http://csharpindepth.com/Articles/General/Singleton.aspx](http://csharpindepth.com/Articles/General/Singleton.aspx)):

	static readonly YourClass_instance = new YourClass();

	// Explicit static constructor tells C# compiler
	// not to mark type as beforefieldinit.
	static YourClass()
	{
	}

	private YourClass()
	{
	    //
	}

	//Visible when reflecting
	public static YourClass Instance
	{
	    get
	    {
	 return _instance;
	    }
	}      
