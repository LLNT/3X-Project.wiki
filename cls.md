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

> `__init__()`<br>
> `__init__(name,weapon_rank,group,skills,ability_limit)`<br>