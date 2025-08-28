<h1 align="center">Welcome to JLib wiki</h1>

<sup>Wiki JLib version: <sub><img src="https://img.shields.io/badge/V0.1 A-CD9804?style=flat" alt="Static Badge" height=14></sub></sup>
***
<br></br>
## ACS Basics
[ZDoom ACS documentation](https://zdoom.org/wiki/ACS) <sub><img src="https://img.shields.io/badge/ZDoom%20Wiki-BC001D?style=flat" alt="Static Badge" height=14></sub><br></br>
[ACS Native functions](https://zdoom.org/wiki/Built-in_ACS_functions) <sub><img src="https://img.shields.io/badge/ZDoom%20Wiki-BC001D?style=flat" alt="Static Badge" height=14></sub><br></br>
[ZDoom UDMF Specials](https://zdoom.org/wiki/Action_specials) <sub><img src="https://img.shields.io/badge/ZDoom%20Wiki-BC001D?style=flat" alt="Static Badge" height=14></sub><br></br>
[Zandronum ACS documentation](https://wiki.zandronum.com/ACS) <sub><img src="https://img.shields.io/badge/Zandronum%20Wiki-5CBD46?style=flat" alt="Static Badge" height=14></sub><br></br>
## ZT-BCC
[ZT-BCC Wiki](https://github.com/zeta-group/zt-bcc/wiki) <sub><img src="https://img.shields.io/badge/Zt--BCC-2b3137?style=flat&amp;logo=github&amp;logoColor=fafbfc" alt="Static Badge" height=14></sub>
## JLib Documentation
<details><summary>   <h4>JDefs.acs</h4></summary>

- ``String: JLib_Build`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
- ``String: JLib_Version`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
- ``Fixed: JLib_VerFixed`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
- Math constants
  - ``Fixed: MathC_Pi`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Tau`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_E`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_SqRt2`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_SqRt3`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_CbRt2`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Phi or MathC_Golden`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Silver`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_SupGolden`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Connective`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Ln2`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Y`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Embree or MathC_Trefethen`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Feigenbaum1`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Feigenbaum2`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: MathC_Cahen`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
- Limits
  - ``Int: (UInt8\UByte)_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Int: (Int8\Byte)_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Int: (UInt16\Word\UShort)_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Int: (Int16\Short)_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Raw: (UInt32\DWord)_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Int: Int32_(Min\Max)`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
- ``CallMethod [ScriptCall]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- ``SectorWait [TagWait]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Fixed-type numbers actions
  - ``FxM [FixedMul]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``FxD [FixedDiv]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``FSqRt [FixedSqRt]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Math
  - ``Distance2D [VectorLength]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Atan2 [VectorAngle]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Atan [VectorAngle(1.0, x)]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Actor actions
  - ``TID_SetPos [SetActorPosition]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_SetVel [SetActorVelocity]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetX [GetActorX]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetY [GetActorY]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetZ [GetActorZ]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetVX [GetActorVelX]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetVY [GetActorVelY]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``TID_GetVZ [GetActorVelZ]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Extra Integer "types"
  - ``(U)Int8 [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``(U)Byte [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``(U)Int16 [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``(U)Short [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``(U)Int32 [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``DWord [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed32 [Int]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Un-stricted "types"
  - ``Fixed_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Int_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Str_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Color "types"
  - ``RGB8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``RGBA8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ARGB8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``sRGB_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``sRGBA_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``sARGB_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``HSV8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``HSVA8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``AHSV8_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Angle "types"
  - ``IDeg_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14> Integer DEeGre (0 - 360)</sub>
  - ``FDeg_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14> Fixed(type) DEeGre (0.0 - 360.0)</sub>
  - ``BAng_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14> Byte Angle (0 - 256)</sub>
  - ``NAng_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14> Normalized angle (0.0 - 1.0)</sub>
- Extra "types"
  - ``Flags_ [Raw]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``AnyPtr_ [Void[]*]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``AnyNRef_ [Void[]?]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``AnyRef_ [Void[]&]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``DynArr_ [Void[]?]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``DynArrPtr_ [Void[]*]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- Alternative script functions
  - ``ACS_Call [ACS_Execute]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_AsyncCall [ACS_ExecuteAlways]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_ResCall [ACS_ExecuteWithResult]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_LockCall [ACS_LockedExecute]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_DoorCall [ACS_LockedExecuteDoor]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_CallWait [ACS_ExecuteWait]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_Pause [ACS_Suspend]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_Stop [ACS_Terminate]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NCall [ACS_NamedExecute]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NAsyncCall [ACS_NamedExecuteAlways]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NResCall [ACS_NamedExecuteWithResult]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NLockCall [ACS_NamedLockedExecute]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NDoorCall [ACS_NamedLockedExecuteDoor]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NCallWait [ACS_NamedExecuteWait]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NPause [ACS_NamedSuspend]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NStop [ACS_NamedTerminate]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_Wait [ScriptWait]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``ACS_NWait [NamedScriptWait]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
- World actions
  - ``Line_GetVar [GetLineUDMFInt]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Line_GetFloatVar [GetLineUDMFFixed]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Sector_GetVar [GetSectorUDMFInt]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Sector_GetFloatVar [GetSectorUDMFFixed]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Side_GetVar [GetSideUDMFInt]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
  - ``Side_GetFloatVar [GetSideUDMFFixed]`` <sub><img src="https://img.shields.io/badge/Alias-25A948?style=flat" alt="Static Badge" height=14></sub>
</details>
<details><summary>   <h4>JCommon.acs</h4></summary>

- ``GV`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``MinPNum``, ``MaxPNum`` <sub><img src="https://img.shields.io/badge/Variable-006EDB?style=flat" alt="Static Badge" height=14></sub>
  - ``ZeroVec2``, ``ZeroVec3``, ``ZeroVec4`` <sub><img src="https://img.shields.io/badge/Variable-006EDB?style=flat" alt="Static Badge" height=14></sub>
- Vectors
  - ``Vec2_T(Num_ X, Y)`` <sub><img src="https://img.shields.io/badge/Type-8244FE?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec3_T(Num_ X, Y, Z)`` <sub><img src="https://img.shields.io/badge/Type-8244FE?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec4_T(Num_ X, Y, Z, W)`` <sub><img src="https://img.shields.io/badge/Type-8244FE?style=flat" alt="Static Badge" height=14></sub>
- Constructors
  - ``Vec2_T* Vec2_C(Num_ X, Y)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec3_T* Vec3_C(Num_ X, Y, Z)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec4_T* Vec4_C(Num_ X, Y, Z, W)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``AnyPtr_ AutoFree(AnyPtr_ Pointer)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
</details>
<details><summary>   <h4>JMath.acs</h4></summary>

- ``MathBI`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Void RotateV3_RPA(Fixed X, Y, Z, NAng_ R, P, A, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Void RotateV3_PA(Fixed X, Y, Z, NAng_ P, A, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Void RotateV3_A(Fixed X, Y, Z, NAng_ A, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed Distance3D(Fixed X, Y, Z)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub><br></br><br></br>
- ``MathRPtr`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
    - ``Vec3_T* RotateV3_RPA(Vec3_T* V3, Vec3_T* RPA)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Vec3_T* RotateV3_PA(Vec3_T* V3, Vec2_T* PA)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Vec3_T* RotateV3_A(Vec3_T* V3, NAng_ A)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub><br></br><br></br>
- ``Math`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ Abs(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ Clamp(Num_ Value, Min, Max)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``UInt8 ByteClamp(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ FMod(Num_ Value, Num_ Max)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``UInt8 ByteFMod(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ Bounce(Num_ Value, Min, Max)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Num_ BounceEx(Num_ Value, Min, Max, Int[]* Direction)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int Sign(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool BSign(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int IRound(Fixed Value, CeilingValue = 0.5)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FRound(Fixed Value, CeilingValue = 0.5)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int IFloor(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FFloor(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int ICeil(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FCeil(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int ITrunc(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FTrunc(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool InRange(Num_ Value, Min, Max)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ NoZero(Num_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Num_ NoZeroC(Num_ Value, Zero_Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - Rotations:
    - ``Void Rotate__WV3_SV2(Fixed X, Y, Z, NAng_ R, P, A, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Void RotateV3_RPA(Vec3_T* V3, Vec3_T* RPA, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Void RotateV3_PA(Vec3_T* V3, Vec2_T* PA, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Void RotateV3_A(Vec3_T* V3, NAng_ A, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Void RAP_To_XYZ(Vec3_T* RAP, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Void XYZ_To_RAP(Vec3_T* XYZ, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed Tan, Ctg, Sec, CSC(NAng_ Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ AngleSwitch(Num_ X, Y, NAng_ Angle)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> [previously: XSin_YCos]</sub>
  - ``Num_ XCos, XSin(Num_ X, NAng_ Angle)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed Distance3D(Vec3_T* V3)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed Map(Fixed Value, fromMin, fromMax, toMin, toMax)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed MapTo(Fixed Value, fromMax, toMax)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed HalfPoint(Fixed Value, Max)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - Means
    - ``Num_ Mean(1-5)(Num_ Value1, ...)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Num_ MeanC(Num_[]* Array)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Num_ Mean(1-5)_Big(Num_ Value1, ...)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Num_ MeanC_Big(Num_[]* Array)``
    - ``Int IPropMean2(Int Value1, Value2)``  <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Proportional mean, ²√(v1 * v2))</sub>
    - ``Fixed FPropMean2(Fixed Value1, Value2)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - Powers
    - ``Int IPower(2-8)(Int Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Fixed FPower(2-8)(Fixed Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ Min(2-5)(Num_ Value1, ...)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Num_ Max(2-5)(Num_ Value1, ...)``  <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Ловит даже на парковке)</sub>
  - ``Num_ GCD2(Num_ Value1, Value2)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int ILCM2(Int Value1, Value2)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FLCM2(Fixed Value1, Fixed Value2)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed DFxD(Fixed Value, Diviser, Origin = 1.0)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed DFxM(Fixed Value, Multiplier, Origin = 1.0)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int DDiv(Int Value, Diviser, Origin = 65536)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Int DMul(Int Value, Multiplier, Origin = 65536)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``Math__NoScope`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed_ "Math_FF_Atan2"(Fixed_ X, Y)`` <sub><img src="https://img.shields.io/badge/Script-BD3000?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed_ "Math_FF_Atan"(Fixed_ X)`` (Script) <sub><img src="https://img.shields.io/badge/Script-BD3000?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed_ "Math_FF_Dist2D"(Fixed_ X, Y)`` (Script) <sub><img src="https://img.shields.io/badge/Script-BD3000?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed_ "Math_FF_Dist3D"(Fixed_ X, Y, Z)`` (Script) <sub><img src="https://img.shields.io/badge/Script-BD3000?style=flat" alt="Static Badge" height=14></sub>
</details>
<details><summary>   <h4>JWorld.acs</h4></summary>

- ``MapRPtr`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec3_T* TID_GetPos(Int TID)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Vec3_T* TID_GetVel(Int TID)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``Map`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Void TID_GetPos(Int TID, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Void TID_GetVel(Int TID, Vec3_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetX(Int TID, X, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetY(Int TID, Y, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetZ(Int TID, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetXY(Int TID, X, Y, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetXZ(Int TID, X, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetYZ(Int TID, Y, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddX(Int TID, X, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddY(Int TID, Y, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddZ(Int TID, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddXY(Int TID, X, Y, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddXZ(Int TID, X, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddYZ(Int TID, Y, Z, Bool Fog = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVX(Int TID, X, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVY(Int TID, Y, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVZ(Int TID, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVXY(Int TID, X, Y, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVXZ(Int TID, X, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_SetVYZ(Int TID, Y, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVX(Int TID, X, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVY(Int TID, Y, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVZ(Int TID, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVXY(Int TID, X, Y, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVXZ(Int TID, X, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Bool TID_AddVYZ(Int TID, Y, Z, Bool Bob = False)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
</details>
<details><summary>   <h4>JGraphic.acs</h4></summary>

**Color namespace template:**
- ``UInt8 Get_[R\G\B\H\S\V]([ColorSpace] Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``UInt8 Set_[R\G\B\H\S\V]([ColorSpace] Color, UInt8 Value)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``UInt8 Inv_[R\G\B\H\S\V]([ColorSpace] Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``UInt8 Inverse([ColorSpace] Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``UInt8 Get(RGB\RGBA\HSV\HSVA)Mean([ColorSpace] Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``[ColorSpace] Combine(All channels, for RGBA8 it will be (UInt8 Red, Green, Blue, Alpha))`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``[ColorSpace] GetMean(2-5)([ColorSpace] Color1, ...)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``[ColorSpace] GetPropMean2)([ColorSpace] Color1, Color2)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
- ``Fixed Get_N[R\G\B\H\S\V]([ColorSpace] Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Normalized channel, 0.0 - 1.0)</sub>
- ``Void To_V(3\4)([ColorSpace] Color, Vec(3\4)_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Convert to 3D or 4D vector)</sub>
- ``Void To_NV(3\4)([ColorSpace] Color, Vec(3\4)_T* Output)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Convert to 3D or 4D vector with normalized values)</sub>
- ``[ColorSpace] From_V(3\4)(Vec(3\4)_T* Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Convert to [ColorSpace] from 3D or 4D vector)</sub>
- ``[ColorSpace] From_NV(3\4)(Vec(3\4)_T* Color)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Convert to [ColorSpace] from 3D or 4D vector with normalized values)</sub>
- ``[ColorSpace] To_(ColorSpace2)([ColorSpace] Color(, UInt8 Alpha = 255 if [ColorSpace] haven't alpha channel but (ColorSpace2) have))`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14> (Convert [ColorSpace] to (ColorSpace2))</sub><br></br><br></br>
- ``RGB8``, ``ARGB8``, ``RGBA8``, ``HSV8``, ``AHSV8``, ``HSVA8`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
- ``Graphics`` <sub><img src="https://img.shields.io/badge/Namespace-4795FF?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_21_9`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_17_10`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_16_10`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_16_9`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_5_4`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_4_3`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed: ARatio_1_1`` <sub><img src="https://img.shields.io/badge/Constant-DB41A8?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed GetRatioScaling(Fixed VHUD_Ratio)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed GetWndRatio()`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed RatioMap(Fixed Value, Fixed VFHUD_Width, Fixed VHUD_Ratio)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed GetRatioScaling(Fixed VHUDRatio)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FullScreenVFHUD(Fixed VFHUD_X, Fixed VFHUD_Y)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed FullScreenVFV2HUD(Vec2_T* VFHUD)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - ``Fixed Pl_FxHlFOV(Int PlayerNumber)`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
  - World 3D point Projections:
    - ``Void Draw_Corona[_[_FO][_FIO][_S[_DL]]]`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Void Draw_WV3Image[_[_FO][_FIO][_S[_DL]]]`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
    - ``Void Draw_WV3Text[_[_FO][_FIO][_S[_DL]]]`` <sub><img src="https://img.shields.io/badge/Function-CF7100?style=flat" alt="Static Badge" height=14></sub>
</details>