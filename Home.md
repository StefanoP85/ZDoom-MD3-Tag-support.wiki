Welcome to the ZDoom-MD3-Tag-support wiki!

Adding support for MD3 tags is easy, and that's not a joke!

You need to define the main character's Actor, `Elf` in the example, and then define the attachée objects, `Railgun` and `CustomWeapon` in the example.

ZDoom does not natively support MD3 Tags, but this can be easily done in ZScript; there are only two problems, that needs some work.

1.  There aren't many options, for reading binary data: I created the `TLittleEndianDataInputStream` class, that reads bytes from a lump and builds structures, like "integer 16 bit", "integer 32 bit", "floating point 32 bit" and "floating point 64 bit": just remember, that a normal value in floating point value is simply a sign, an exponent and a mantissa, that are combined easily using the power of two ( ** operator); special values are considered first.

2. I didn't find an easy way to get the current animation frame of a model in ZScript, so I had to took the hard way: parse a MODELDEF file, find the sprites bound to the animation frames and then checking at runtime the current state frame of the actor's state machine.

The last point is easier to do than to describe, actually: I just use a static event handler, that runs at game's startup, to read the MODELDEF lumps using a `ScriptScanner` and the MD3 models using the aforementioned `TLittleEndianDataInputStream` into a table of models and tags; then a second step is required, because at the first time it's not possible to call the `Actor.GetSpriteIndex` function, so a temporary table is used and then discarded.

The first step is this simple: `Initialize()` and `Finalize()` perform the necessary resources acquisition and disposal, and the `ReadModel` reads the specified MODELDEF lumps for the specified actor classes; both the attachée and attachments must be processed.


```
	override void OnRegister()
	{
		super.OnRegister();
		Initialize();
		ReadModel("MODELDEFS/Elf.txt", 'Elf');
		ReadModel("MODELDEFS/Railgun.txt", 'Railgun');
		ReadModel("MODELDEFS/Weapon.txt", 'CustomWeapon');
		Finalize();
	}
```

The game code is even simpler: the character must simply reference the attachment, it's not necessarily required to have it in the inventory; the `TagLinkActor` performs the linkage of the attachment, at the right position and with the right rotation.

```
	override void Tick()
	{
		super.Tick();
		if (CarriedWeapon)
			TagLinkActor(CarriedWeapon, "tag_weapon");
	}
	void Attach()
	{
		int RandomChoice = Random(0, 1);
		if (RandomChoice == 0)
			CarriedWeapon = Spawn('Railgun');
		else
			CarriedWeapon = Spawn('CustomWeapon');
	}
	void Detach()
	{
		CarriedWeapon.Destroy();
		CarriedWeapon = null;
	}
```


[Video example](https://github.com/StefanoP85/ZDoom-MD3-Tag-support/tree/main/Wiki/Example.mp4)