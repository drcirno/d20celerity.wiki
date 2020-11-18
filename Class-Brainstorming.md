Class: d20celerityClass

Fields:
* -id: long
* -name: String
* -hd: HitDice (enum)
* -sp: SkillPoint (enum)
* -gold: int
* -cskills: List<Skill>
* -cfeatures: List<ClassFeature>
* -crows: List<ClassRow>
* -url: String
* -bab: BaseAttackBonus (enum)
* -fort: boolean
* -ref: boolean
* -will: boolean
* -isBaseClass: boolean
* -creq: List<ClassReq>

Methods:
* +getter/setter
* +toHTML(): String

=========================

Class: ClassRow

Fields:
* -level: int
* -babadd: double
* -fortadd: double
* -refadd: double
* -willadd: double
* -special: List<ClassFeature>

Methods:
* +getter/setter
* +toHTML(): String

===========================

Class: ClassFeature

Fields:
* -id: long
* -name: String
* -type: AbilityType (enum)
* -desc: String

Methods:
* +toHTML(): String

===========================

AbstractClass: ClassReq

Methods:
* +validate(): boolean
* +toHTML(): String

===========================

Class: BABReq extends ClassReq

===========================

Class: SkillReq extends ClassReq

===========================

Class: FeatReq extends ClassReq

===========================

Class: CFReq extends ClassReq

===========================

Enum: HitDice

D4, D6, D8, D10, D12

===========================

Enum: SkillPoint

INT2, INT4, INT6, INT8

===========================

Enum: BaseAttackBonus

GOOD, MEDIUM, POOR

===========================

Enum: AbilityType

NONE, EX, SU

===========================