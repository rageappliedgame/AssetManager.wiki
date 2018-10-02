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

# Singleton Pattern for Java

In Java the preferred (and simplest) way to create a singleton is to change the **class** keyword into **enum**, which forces the compiler to enforce the single instance correctly. 

(see [https://dzone.com/articles/java-singletons-using-enum](https://dzone.com/articles/java-singletons-using-enum)):


	public enum YourClass {

	INSTANCE;

	public static YourClass getInstance() {
		return YourClass.INSTANCE;
	}

	}