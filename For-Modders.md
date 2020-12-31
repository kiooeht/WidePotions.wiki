Wide Potions works off of a whitelist. Whenever a potion reward is generated, if that potion is in the whitelist, it has a chance to become wide. 

**If you want the potions from your mod(s) to be wide, you need to tell Wide Potion to whitelist them.**

There are two types of wide potions: Simple and Complex. Simple is easy, if your potion works with Sacred Bark, it will work with Simple. Complex requires you to make a new class that inherits from `WidePotion` to customize the `use`/`getPotency` of your potion's wide variant.

## API

### Simple
* `WidePotionsMod.whitelistSimplePotion(String potionID)`
  * `potionID` the ID of your potion
  * Simple works by multiplying your potion's potency by 2.5 (rounded down). If `floor(potency * 2.5) == potency * 2`, then the wide potency will be multiplied by 2.5 (rounded up). (ex. `floor(1 * 2.5) == 2` so wide potency will be `ceil(1 * 2.5)` aka. `3`).

### Complex
* `WidePotionsMod.whitelistComplexPotion(String potionID, WidePotion potion)`
  * `potionID` the ID of your potion
  * `potion` an instance of your wide potion that inherits from `WidePotion`

### Custom Name and/or Description

If you want your potion to have a custom name and/or description when wide instead of having "Wide" prepended to the name (ex. wide Snecko Oil is called "Grand Snecko Oil") add an entry to your PotionStrings json using the same id as your potion but with `widepotions:` prepended to the id ([see example below](#custom-name)).

If you give it a custom description, only the first index of `DESCRIPTIONS` is used and `potency` is passed using `String.format()`.

If you only want a custom name or only want a custom description, you can leave out the other and the normal description/name will be used.

## Console Command
To help test your wide potions, Wide Potions includes a new command for the [BaseMod dev console](https://github.com/daviscook477/BaseMod/wiki/Console): `widepotion`. It takes one argument of the potion ID and includes autocomplete like the BaseMod `potion` command.

## Examples

### Whitelisting Potions

```java
@Override
public void receivePostInitialize()
{
	if (Loader.isModLoaded("widePotions")) {
		WidePotionsMod.whitelistSimplePotion(MyPotion.POTION_ID);
		WidePotionsMod.whitelistComplexPotion(MyOtherPotion.POTION_ID, new WideMyOtherPotion());
	}
}
```

### Complex Wide Potion (Wide Weak Potion)

```java
public class WideWeakenPotion extends WidePotion
{
    public WideWeakenPotion()
    {
        super(new WeakenPotion());
        targetRequired = false;
    }

    @Override
    public void use(AbstractCreature target)
    {
        for (AbstractMonster m : AbstractDungeon.getMonsters().monsters) {
            if (!m.isDeadOrEscaped()) {
                addToBot(new ApplyPowerAction(m, AbstractDungeon.player, new WeakPower(m, potency, false), potency));
            }
        }
    }

    @Override
    public int getPotency(int ascensionLevel)
    {
        return getPotion().getPotency(ascensionLevel) * 2;
    }
}
```

### Custom Name/Description
If this is your original PotionStrings json.
```json
{
	"mymodid:MyPotion": {
		"NAME": "My Potion",
		"DESCRIPTIONS": [
			"My potion has potency #b",
			"."
		]
	}
}
```
#### Custom Name
This will name the wide variant of your potion "My Potion is WIDE" instead of the normal "Wide My Potion".
```json
{
	"mymodid:MyPotion": {
		"NAME": "My Potion",
		"DESCRIPTIONS": [
			"My potion has potency #b",
			"."
		]
	},
	"widepotions:mymodid:MyPotion": {
		"NAME": "My Potion is WIDE"
	}
}
```
#### Custom Description
```json
{
	"mymodid:MyPotion": {
		"NAME": "My Potion",
		"DESCRIPTIONS": [
			"My potion has potency #b",
			"."
		]
	},
	"widepotions:mymodid:MyPotion": {
		"DESCRIPTIONS": [
			"My WIDE potion is super WIDE and has a potency of #b%1$d."
		]
	}
}
```