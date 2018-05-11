# Module `cls`

## `class Cls`
A class representing one particular "Class" (see game concepts). <br>

| Member | Type | Description | Example |
| - | - | - | - |
| name | str | name of the "class" | "Lord" |
| weapon_rank | Dict[str,int] | basic weapon rank | {"Sword":1,"Lance":0,...} |
| cls_group | str | "class" group | "Infantry" |
| cls_skills | List[str] | "class" skill | ["Prayer","Continue"] |
| ability_limit | Dict[str,int] | ability limit of the "class" | {"MHP":60,"STR":20,...} |

* **`__init__()`** <br>
> Default constructor. <br>
* **`__init__(name,weapon_rank,group,skills,ability_limit)`**<br> 
> Constructor. Fill the members.<br>

## `class ClsBank`
A class whose member containes objects of every "Class" as a dict.

| Member | Type | Description | Example |
| - | - | - | - |
| cls_bank | Dict[str,Cls] | mapping name to the Cls object | {"Lord":Cls("Lord",wp_rank,"Infantry",skills,abl_limit)} |

* **`__init__()`** <br>
> Default constructor. <br>
* **`__init__(self,typenamlist,weapon_ranks,cls_group,skills,ability_limit)`**<br>
> Constructor. Fill the dict.<br>

## `class Main`
A wrapper to get the ClsBank object.

| Member | Type | Description | Example |
| - | - | - | - |
| cls_bank | Dict[str,Cls] | the same thing as `ClsBank.cls_bank` | {"Lord":Cls()} |

* **`__init__()`**<br>
> Default constructor. <br>
* **`__init__(self,data)`** <br>
> Constructor. Get a ClsBank object from a data object. Check the `data_loader` module.<br>
