---
title: Quat
kind: class
longname: Quat
description: A set of 4-dimensional coordinates used to represent rotation in 3-dimensional space.
---

# Quat

<SourceLink href="/source/math/quat-ts/#L21" label="Quat.ts:21" />

A set of 4-dimensional coordinates used to represent rotation in 3-dimensional space.

---

## Constructor

<Signature code="new Quat(x?: Number, y?: Number, z?: Number, w?: Number): Quat" />

**Parameters**

- `x` (Number, optional, default: "0.0") — The X component.
- `y` (Number, optional, default: "0.0") — The Y component.
- `z` (Number, optional, default: "0.0") — The Z component.
- `w` (Number, optional, default: "0.0") — The W component.

---

## Instance Methods

<MemberHeading id="iszero" depth="3" name="isZero" sig="isZero(): boolean" />

<MemberMeta sourceHref="/source/math/quat-ts/#L232" sourceLabel="Quat.ts:232" />

Returns true if the components are zero.

**Returns**

- `boolean`

<MemberHeading id="isnan" depth="3" name="isNaN" sig="isNaN(): boolean" />

<MemberMeta sourceHref="/source/math/quat-ts/#L241" sourceLabel="Quat.ts:241" />

Returns true if a component is NaN.

**Returns**

- `boolean`

<MemberHeading id="clear" depth="3" name="clear" sig="clear(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L250" sourceLabel="Quat.ts:250" />

Clear Quat. Sets zeroes.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="set" depth="3" name="set" sig="set(x?: Number, y?: Number, z?: Number, w?: Number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L264" sourceLabel="Quat.ts:264" />

Sets Quat values.

**Parameters**

- `x` (Number, optional, default: "0.0") — The X component.
- `y` (Number, optional, default: "0.0") — The Y component.
- `z` (Number, optional, default: "0.0") — The Z component.
- `w` (Number, optional, default: "0.0") — The W component.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="copy" depth="3" name="copy" sig="copy(q: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L278" sourceLabel="Quat.ts:278" />

Copy Quat values.

**Parameters**

- `q` ([Quat](/quat)) — Copy Quat.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="setidentity" depth="3" name="setIdentity" sig="setIdentity(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L291" sourceLabel="Quat.ts:291" />

Set current Quat instance to identity Quat.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="clone" depth="3" name="clone" sig="clone(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L304" sourceLabel="Quat.ts:304" />

Duplicates a Quat instance.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="add" depth="3" name="add" sig="add(q: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L314" sourceLabel="Quat.ts:314" />

Computes the componentwise sum of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to add.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="addres" depth="3" name="addRes" sig="addRes(q: Quat, res: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L325" sourceLabel="Quat.ts:325" />

Computes the componentwise sum of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to add.
- `res` ([Quat](/quat)) — Output quaternion.

**Returns**

- [`Quat`](/quat) — Result quaternion.

<MemberHeading id="sub" depth="3" name="sub" sig="sub(q: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L335" sourceLabel="Quat.ts:335" />

Computes the componentwise difference of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to subtract.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="scaleto" depth="3" name="scaleTo" sig="scaleTo(scale: Number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L345" sourceLabel="Quat.ts:345" />

Multiplies the provided Quat componentwise by the provided scalar.

**Parameters**

- `scale` (Number) — The scalar to multiply with.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="scale" depth="3" name="scale" sig="scale(scale: Number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L355" sourceLabel="Quat.ts:355" />

Multiplies the provided Quat componentwise.

**Parameters**

- `scale` (Number) — The scalar to multiply with.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="tovec" depth="3" name="toVec" sig="toVec(): Array.<number>" />

<MemberMeta sourceHref="/source/math/quat-ts/#L368" sourceLabel="Quat.ts:368" />

Converts Quat values to array.

**Returns**

- `Array.<number>`

<MemberHeading id="setlookrotation" depth="3" name="setLookRotation" sig="setLookRotation(forward: Vec3, up: Vec3): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L383" sourceLabel="Quat.ts:383" />

Sets rotation with the given heading and up vectors.

**Parameters**

- `forward` ([Vec3](/vec3)) — Heading target coordinates.
- `up` ([Vec3](/vec3)) — Up vector.

**Returns**

- [`Quat`](/quat)

<MemberHeading
  id="setfromsphericalcoords"
  depth="3"
  name="setFromSphericalCoords"
  sig="setFromSphericalCoords(
	lat: number,
	lon: number,
	angle: number,
): Quat"
/>

<MemberMeta sourceHref="/source/math/quat-ts/#L426" sourceLabel="Quat.ts:426" />

Sets current quaternion by spherical coordinates.

**Parameters**

- `lat` (number) — Latitude.
- `lon` (number) — Longitude.
- `angle` (number) — Angle in radians.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getsphericalcoords" depth="3" name="getSphericalCoords" sig="getSphericalCoords(): Object" />

<MemberMeta sourceHref="/source/math/quat-ts/#L447" sourceLabel="Quat.ts:447" />

Gets spherical coordinates.

**Returns**

- `Object` — Returns object with latitude, longitude and alpha.

<MemberHeading id="setfromaxisangle" depth="3" name="setFromAxisAngle" sig="setFromAxisAngle(axis: Vec3, angle: number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L486" sourceLabel="Quat.ts:486" />

Sets current Quat representing a rotation around an axis.

**Parameters**

- `axis` ([Vec3](/vec3)) — The axis of rotation.
- `angle` (number) — The angle in radians to rotate around the axis.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getaxisangle" depth="3" name="getAxisAngle" sig="getAxisAngle(): QuatAxisAngle" />

<MemberMeta sourceHref="/source/math/quat-ts/#L505" sourceLabel="Quat.ts:505" />

Returns axis and angle of the current Quat.

**Returns**

- [`QuatAxisAngle`](/quataxisangle) — Axis-angle representation.

<MemberHeading id="sinpitch" depth="3" name="_sinPitch" sig="_sinPitch(): number" />

<MemberMeta badges="protected" sourceHref="/source/math/quat-ts/#L536" sourceLabel="Quat.ts:536" />

Sine of the pitch angle - the shared term of the euler decomposition below.

**Returns**

- `number`

<MemberHeading id="ateulerpole" depth="3" name="_atEulerPole" sig="_atEulerPole(): boolean" />

<MemberMeta badges="protected" sourceHref="/source/math/quat-ts/#L546" sourceLabel="Quat.ts:546" />

True when the rotation looks straight up or down (gimbal lock): the getters then return roll 0 and put the whole turn into yaw.

**Returns**

- `boolean`

<MemberHeading
  id="setfromeulerangles"
  depth="3"
  name="setFromEulerAngles"
  sig="setFromEulerAngles(
	pitch: number,
	yaw: number,
	roll: number,
): Quat"
/>

<MemberMeta sourceHref="/source/math/quat-ts/#L594" sourceLabel="Quat.ts:594" />

Sets current Quat by Euler's angles in the aerospace NED body frame (X forward, Y right, Z down): roll around X, pitch around Y and yaw around Z, applied in the order q = Rz(yaw) \* Ry(pitch) \* Rx(roll). The inverse of [Quat#getEulerAngles](/quat#geteulerangles). For the OpenGL camera frame use `Quat#setPitchYawRoll` instead; a Quat built by one of these pairs can't be read with the other.

**Parameters**

- `pitch` (number) — Pitch angle around Y in radians.
- `yaw` (number) — Yaw angle around Z in radians.
- `roll` (number) — Roll angle around X in radians.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="geteulerangles" depth="3" name="getEulerAngles" sig="getEulerAngles(): Object" />

<MemberMeta sourceHref="/source/math/quat-ts/#L627" sourceLabel="Quat.ts:627" />

Returns Euler's angles of the current Quat in the aerospace NED body frame (X forward, Y right, Z down): roll around X, pitch around Y and yaw around Z, for the order q = Rz(yaw) \* Ry(pitch) \* Rx(roll). The inverse of [Quat#setFromEulerAngles](/quat#setfromeulerangles) for a pitch in (-PI/2, PI/2). For the OpenGL camera frame use `Quat#getPitch`, `Quat#getYaw` and `Quat#getRoll` instead.

**Returns**

- `Object`

<MemberHeading id="setfrommatrix4" depth="3" name="setFromMatrix4" sig="setFromMatrix4(mx: Mat4): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L655" sourceLabel="Quat.ts:655" />

Computes a Quat from the provided 4x4 matrix instance.

**Parameters**

- `mx` ([Mat4](/mat4)) — The rotation matrix.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getmat4" depth="3" name="getMat4" sig="getMat4(out?: Mat4): Mat4" />

<MemberMeta sourceHref="/source/math/quat-ts/#L704" sourceLabel="Quat.ts:704" />

Converts current Quat to the rotation 4x4 matrix.

**Parameters**

- `out` ([Mat4](/mat4), optional) — Output matrix.

**Returns**

- [`Mat4`](/mat4)

<MemberHeading id="getmat3" depth="3" name="getMat3" sig="getMat3(): Mat3" />

<MemberMeta sourceHref="/source/math/quat-ts/#L744" sourceLabel="Quat.ts:744" />

Converts current Quat to the rotation 3x3 matrix.

**Returns**

- [`Mat3`](/mat3)

* **TODO:**
  - NOT TESTED

<MemberHeading id="mulvec3" depth="3" name="mulVec3" sig="mulVec3(v: Vec3): Vec3" />

<MemberMeta sourceHref="/source/math/quat-ts/#L786" sourceLabel="Quat.ts:786" />

Returns quaternion and vector production.

**Parameters**

- `v` ([Vec3](/vec3)) — 3d Vector.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="mulvec3res" depth="3" name="mulVec3Res" sig="mulVec3Res(v: Vec3, res: Vec3): Vec3" />

<MemberMeta sourceHref="/source/math/quat-ts/#L819" sourceLabel="Quat.ts:819" />

Returns quaternion and vector production.

**Parameters**

- `v` ([Vec3](/vec3)) — 3d Vector.
- `res` ([Vec3](/vec3)) — result output vector.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="mul" depth="3" name="mul" sig="mul(q: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L902" sourceLabel="Quat.ts:902" />

Computes the product of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to multiply.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="mulres" depth="3" name="mulRes" sig="mulRes(q: Quat, res: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L877" sourceLabel="Quat.ts:877" />

Computes the product of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to multiply.
- `res` ([Quat](/quat)) — Output quaternion.

**Returns**

- [`Quat`](/quat) — Result quaternion.

<MemberHeading id="mula" depth="3" name="mulA" sig="mulA(q: Quat): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L902" sourceLabel="Quat.ts:902" />

Computes the product of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Quat to multiply.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="conjugate" depth="3" name="conjugate" sig="conjugate(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L926" sourceLabel="Quat.ts:926" />

Returns the conjugate of the current quaternion.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="inverse" depth="3" name="inverse" sig="inverse(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L935" sourceLabel="Quat.ts:935" />

Computes the inverse of the Quat.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="magnitude" depth="3" name="magnitude" sig="magnitude(): number" />

<MemberMeta sourceHref="/source/math/quat-ts/#L945" sourceLabel="Quat.ts:945" />

Computes a magnitude of the Quat.

**Returns**

- `number`

<MemberHeading id="magnitude2" depth="3" name="magnitude2" sig="magnitude2(): number" />

<MemberMeta sourceHref="/source/math/quat-ts/#L958" sourceLabel="Quat.ts:958" />

Computes a squared magnitude of the Quat.

**Returns**

- `number`

<MemberHeading id="dot" depth="3" name="dot" sig="dot(q: Quat): number" />

<MemberMeta sourceHref="/source/math/quat-ts/#L972" sourceLabel="Quat.ts:972" />

Computes the dot (scalar) product of two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Second quaternion.

**Returns**

- `number`

<MemberHeading id="normalize" depth="3" name="normalize" sig="normalize(): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L981" sourceLabel="Quat.ts:981" />

Current Quat normalization.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="isequal" depth="3" name="isEqual" sig="isEqual(q: Quat): Boolean" />

<MemberMeta sourceHref="/source/math/quat-ts/#L1011" sourceLabel="Quat.ts:1011" />

Compares two Quats.

**Parameters**

- `q` ([Quat](/quat)) — Second quaternion.

**Returns**

- `Boolean`

<MemberHeading id="slerp" depth="3" name="slerp" sig="slerp(b: Quat, t: number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L1023" sourceLabel="Quat.ts:1023" />

Performs a spherical linear interpolation between two Quats.

**Parameters**

- `b` ([Quat](/quat)) — The end rotation Quat.
- `t` (number) — interpolation amount between the two Quats.

**Returns**

- [`Quat`](/quat)

## Static Methods

<MemberHeading id="xrotation" depth="3" name="xRotation" sig="xRotation(a: number): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L76" sourceLabel="Quat.ts:76" />

Returns a Quat represents rotation around X axis.

**Parameters**

- `a` (number) — The angle in radians to rotate around the axis.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="yrotation" depth="3" name="yRotation" sig="yRotation(a: number): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L87" sourceLabel="Quat.ts:87" />

Returns a Quat represents rotation around Y axis.

**Parameters**

- `a` (number) — The angle in radians to rotate around the axis.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="zrotation" depth="3" name="zRotation" sig="zRotation(a: number): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L98" sourceLabel="Quat.ts:98" />

Returns a Quat represents rotation around Z axis.

**Parameters**

- `a` (number) — The angle in radians to rotate around the axis.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="axisangletoquat" depth="3" name="axisAngleToQuat" sig="axisAngleToQuat(axis: Vec3, angle?: number): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L110" sourceLabel="Quat.ts:110" />

Computes a Quat representing a rotation around an axis.

**Parameters**

- `axis` ([Vec3](/vec3)) — The axis of rotation.
- `angle` (number, optional, default: "0.0") — The angle in radians to rotate around the axis.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getlookrotation" depth="3" name="getLookRotation" sig="getLookRotation(forward: Vec3, up: Vec3): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L124" sourceLabel="Quat.ts:124" />

Computes a rotation from the given heading and up vector.

**Parameters**

- `forward` ([Vec3](/vec3)) — Heading target coordinates.
- `up` ([Vec3](/vec3)) — Up vector.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getlookatsourcedest" depth="3" name="getLookAtSourceDest" sig="getLookAtSourceDest(sourcePoint: Vec3, destPoint: Vec3): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L156" sourceLabel="Quat.ts:156" />

Computes a Quat from source point heading to the destination point.

**Parameters**

- `sourcePoint` ([Vec3](/vec3)) — Source coordinate.
- `destPoint` ([Vec3](/vec3)) — Destination coordinate.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getrotationbetweenvectors" depth="3" name="getRotationBetweenVectors" sig="getRotationBetweenVectors(u: Vec3, v: Vec3): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L177" sourceLabel="Quat.ts:177" />

Computes rotation between two vectors.

**Parameters**

- `u` ([Vec3](/vec3)) — First vector.
- `v` ([Vec3](/vec3)) — Second vector.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="getrotationbetweenvectorsres" depth="3" name="getRotationBetweenVectorsRes" sig="getRotationBetweenVectorsRes(u: Vec3, v: Vec3, res: Quat): Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L189" sourceLabel="Quat.ts:189" />

Computes rotation between two vectors.

**Parameters**

- `u` ([Vec3](/vec3)) — First vector.
- `v` ([Vec3](/vec3)) — Second vector.
- `res` ([Quat](/quat)) — Output quaternion.

**Returns**

- [`Quat`](/quat)

<MemberHeading
  id="getrotationbetweenvectorsup"
  depth="3"
  name="getRotationBetweenVectorsUp"
  sig="getRotationBetweenVectorsUp(
	source: Vec3,
	dest: Vec3,
	up: Vec3,
): Quat"
/>

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L210" sourceLabel="Quat.ts:210" />

Computes rotation between two vectors. Uses the `up` vector when vectors are exactly opposite. Returns identity when vectors are exactly equal.

**Parameters**

- `source` ([Vec3](/vec3)) — First vector.
- `dest` ([Vec3](/vec3)) — Second vector.
- `up` ([Vec3](/vec3)) — Up vector.

**Returns**

- [`Quat`](/quat)

## Other

<MemberHeading id="identity" depth="3" name="IDENTITY" sig="IDENTITY: Quat" />

<MemberMeta badges="static" sourceHref="/source/math/quat-ts/#L66" sourceLabel="Quat.ts:66" />

Identity Quat.
