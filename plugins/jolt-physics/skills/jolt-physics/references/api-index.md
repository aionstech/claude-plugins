# Jolt API index

Every public header under `Jolt/` with the classes and structs it declares. Use it to find which header to read for a type, then read that header in the Jolt source (comments there are the reference docs).


## Jolt/AABBTree

- `AABBTreeBuilder.h`: AABBTreeBuilder, AABBTreeBuilderStats, Node
- `AABBTreeToBuffer.h`: AABBTreeToBuffer, NodeData

## Jolt/AABBTree/NodeCodec

- `NodeCodecQuadTreeHalfFloat.h`: DecodingContext, EncodingContext, Header, Node, NodeCodecQuadTreeHalfFloat

## Jolt/AABBTree/TriangleCodec

- `TriangleCodecIndexed8BitPackSOA4Flags.h`: DecodingContext, EncodingContext, TriangleBlock, TriangleBlockHeader, TriangleCodecIndexed8BitPackSOA4Flags, TriangleHeader, ValidationContext, VertexData

## Jolt/Compute

- `ComputeBuffer.h`: ComputeBuffer
- `ComputeQueue.h`: ComputeQueue
- `ComputeShader.h`: ComputeShader
- `ComputeSystem.h`: ComputeSystem

## Jolt/Compute/CPU

- `ComputeBufferCPU.h`: ComputeBufferCPU
- `ComputeQueueCPU.h`: ComputeQueueCPU
- `ComputeShaderCPU.h`: ComputeShaderCPU
- `ComputeSystemCPU.h`: ComputeSystemCPU
- `HLSLToCPP.h`: Mat44
- `ShaderWrapper.h`: ShaderWrapper
- `WrapShaderBegin.h`: JPH_SHADER_CLASS_NAME

## Jolt/Compute/DX12

- `ComputeBufferDX12.h`: ComputeBufferDX12
- `ComputeQueueDX12.h`: ComputeQueueDX12
- `ComputeShaderDX12.h`: ComputeShaderDX12
- `ComputeSystemDX12.h`: ComputeSystemDX12
- `ComputeSystemDX12Impl.h`: ComputeSystemDX12Impl

## Jolt/Compute/MTL

- `ComputeBufferMTL.h`: ComputeBufferMTL
- `ComputeQueueMTL.h`: ComputeQueueMTL
- `ComputeShaderMTL.h`: ComputeShaderMTL
- `ComputeSystemMTL.h`: ComputeSystemMTL
- `ComputeSystemMTLImpl.h`: ComputeSystemMTLImpl

## Jolt/Compute/VK

- `BufferVK.h`: BufferVK, MemoryVK
- `ComputeBufferVK.h`: ComputeBufferVK
- `ComputeQueueVK.h`: ComputeQueueVK
- `ComputeShaderVK.h`: ComputeShaderVK
- `ComputeSystemVK.h`: ComputeSystemVK
- `ComputeSystemVKImpl.h`: ComputeSystemVKImpl
- `ComputeSystemVKWithAllocator.h`: ComputeSystemVKWithAllocator, Memory, MemoryKey

## Jolt/Compute/WGPU

- `ComputeBufferWGPU.h`: ComputeBufferWGPU
- `ComputeQueueWGPU.h`: ComputeQueueWGPU
- `ComputeShaderWGPU.h`: Binding, ComputeShaderWGPU
- `ComputeSystemWGPU.h`: ComputeSystemWGPU
- `ComputeSystemWGPUImpl.h`: ComputeSystemWGPUImpl

## Jolt/Core

- `ByteBuffer.h`: ByteBuffer
- `Color.h`: JPH_EXPORT_GCC_BUG_WORKAROUND
- `FPControlWord.h`: FPControlWord
- `FPException.h`: FPExceptionDisableDivByZero, FPExceptionDisableInvalid, FPExceptionDisableOverflow, FPExceptionsEnable
- `FPFlushDenormals.h`: FPFlushDenormals
- `Factory.h`: Factory
- `FixedSizeFreeList.h`: Batch, FixedSizeFreeList, ObjectStorage
- `HashCombine.h`: Hash
- `HashTable.h`: HashTable, IteratorBase
- `IssueReporting.h`: AssertLastParam
- `JobSystem.h`: Barrier, Job, JobHandle, JobSystem
- `JobSystemSingleThreaded.h`: BarrierImpl, JobSystemSingleThreaded
- `JobSystemThreadPool.h`: JobSystemThreadPool, Node
- `JobSystemWithBarrier.h`: BarrierImpl, JobSystemWithBarrier
- `LinearCurve.h`: LinearCurve, Point
- `LockFreeHashMap.h`: Iterator, KeyValue, LFHMAllocator, LFHMAllocatorContext, LockFreeHashMap
- `Mutex.h`: Mutex, MutexBase, SharedMutex, SharedMutexBase
- `MutexArray.h`: MutexArray, MutexStorage
- `NonCopyable.h`: NonCopyable
- `Profiler.h`: Aggregator, ExternalProfileMeasurement, JPH_EXPORT_GCC_BUG_WORKAROUND, ProfileMeasurement, ProfileThread, Profiler, ThreadSamples
- `RTTI.h`: BaseClass, RTTI
- `Reference.h`: Ref, RefConst, RefTarget, RefTargetVirtual
- `STLAlignedAllocator.h`: STLAlignedAllocator
- `STLAllocator.h`: STLAllocator
- `STLLocalAllocator.h`: STLLocalAllocator
- `STLTempAllocator.h`: STLTempAllocator
- `ScopeExit.h`: ScopeExit
- `Semaphore.h`: Semaphore
- `StreamIn.h`: StreamIn
- `StreamOut.h`: StreamOut
- `StreamWrapper.h`: StreamInWrapper, StreamOutWrapper
- `StridedPtr.h`: StridedPtr
- `TempAllocator.h`: TempAllocator, TempAllocatorImpl, TempAllocatorImplWithMallocFallback, TempAllocatorMalloc
- `UnorderedMap.h`: UnorderedMap, UnorderedMapDetail
- `UnorderedSet.h`: UnorderedSet, UnorderedSetDetail

## Jolt/Geometry

- `ConvexHullBuilder.h`: ConvexHullBuilder, Coplanar, Edge, Face, FullEdge
- `ConvexHullBuilder2D.h`: ConvexHullBuilder2D, Edge
- `ConvexSupport.h`: AddConvexRadius, MinkowskiDifference, PointConvexSupport, PolygonConvexSupport, TransformedConvexObject, TriangleConvexSupport
- `EPAConvexHullBuilder.h`: EPAConvexHullBuilder, Edge, Points, StackEntry, Triangle, TriangleFactory, TriangleQueue
- `EPAPenetrationDepth.h`: EPAPenetrationDepth, SupportPoints
- `Ellipse.h`: Ellipse
- `GJKClosestPoint.h`: GJKClosestPoint
- `IndexedTriangle.h`: IndexedTriangle, IndexedTriangleNoMaterial
- `MortonCode.h`: MortonCode
- `OrientedBox.h`: JPH_EXPORT_GCC_BUG_WORKAROUND
- `RayAABox.h`: RayInvDirection
- `Triangle.h`: Triangle

## Jolt/ObjectStream

- `ObjectStream.h`: IObjectStreamIn, IObjectStreamOut, ObjectStream
- `ObjectStreamBinaryIn.h`: ObjectStreamBinaryIn
- `ObjectStreamBinaryOut.h`: ObjectStreamBinaryOut
- `ObjectStreamIn.h`: AttributeDescription, ClassDescription, Link, ObjectInfo, ObjectStreamIn
- `ObjectStreamOut.h`: ObjectInfo, ObjectStreamOut
- `ObjectStreamTextIn.h`: ObjectStreamTextIn
- `ObjectStreamTextOut.h`: ObjectStreamTextOut
- `SerializableAttribute.h`: SerializableAttribute
- `SerializableObject.h`: SerializableObject

## Jolt/Physics

- `DeterminismLog.h`: DeterminismLog
- `IslandBuilder.h`: BodyLink, IslandBuilder, IslandStats, LinkValidation
- `LargeIslandSplitter.h`: LargeIslandSplitter, Split, Splits
- `PhysicsLock.h`: LockData, PhysicsLock, SharedLock, UniqueLock
- `PhysicsScene.h`: ConnectedConstraint, PhysicsScene
- `PhysicsSettings.h`: PhysicsSettings
- `PhysicsStepListener.h`: PhysicsStepListener, PhysicsStepListenerContext
- `PhysicsSystem.h`: PhysicsSystem
- `PhysicsUpdateContext.h`: BodyPairQueue, CCDBody, PhysicsUpdateContext, Step
- `StateRecorder.h`: StateRecorder, StateRecorderFilter
- `StateRecorderImpl.h`: StateRecorderImpl

## Jolt/Physics/Body

- `BodyAccess.h`: BodyAccess, Grant
- `BodyActivationListener.h`: BodyActivationListener
- `BodyCreationSettings.h`: BodyCreationSettings
- `BodyFilter.h`: BodyDrawFilter, BodyFilter, IgnoreMultipleBodiesFilter, IgnoreSingleBodyFilter, IgnoreSingleBodyFilterChained
- `BodyID.h`: BodyID
- `BodyInterface.h`: BodyInterface
- `BodyLock.h`: BodyLockBase, BodyLockRead, BodyLockWrite
- `BodyLockInterface.h`: BodyLockInterface, BodyLockInterfaceLocking, BodyLockInterfaceNoLock
- `BodyLockMulti.h`: BodyLockMultiBase, BodyLockMultiRead, BodyLockMultiWrite
- `BodyManager.h`: BodyManager, BodyStats, DrawSettings, GrantActiveBodiesAccess
- `BodyPair.h`: BodyPair
- `MassProperties.h`: MassProperties
- `MotionProperties.h`: MotionProperties, SimulationStats

## Jolt/Physics/Character

- `Character.h`: Character, CharacterSettings
- `CharacterBase.h`: CharacterBase, CharacterBaseSettings
- `CharacterID.h`: CharacterID
- `CharacterVirtual.h`: CharacterContact, CharacterContactKey, CharacterContactListener, CharacterContactSettings, CharacterVirtual, CharacterVirtualSettings, CharacterVsCharacterCollision, CharacterVsCharacterCollisionSimple, Constraint, ContactCastCollector, ContactCollector, ContactOrderingPredicate, ExtendedUpdateSettings, ListenerContactValue

## Jolt/Physics/Collision

- `AABoxCast.h`: AABoxCast
- `CastConvexVsTriangles.h`: CastConvexVsTriangles
- `CastResult.h`: BroadPhaseCastResult, RayCastResult
- `CastSphereVsTriangles.h`: CastSphereVsTriangles
- `CollideConvexVsTriangles.h`: CollideConvexVsTriangles
- `CollidePointResult.h`: CollidePointResult
- `CollideShape.h`: CollideSettingsBase, CollideShapeResult, CollideShapeSettings
- `CollideShapeVsShapePerLeaf.h`: LeafShape, MyCollector
- `CollideSoftBodyVertexIterator.h`: CollideSoftBodyVertexIterator
- `CollideSoftBodyVerticesVsTriangles.h`: CollideSoftBodyVerticesVsTriangles
- `CollideSphereVsTriangles.h`: CollideSphereVsTriangles
- `CollisionCollector.h`: CollisionCollector, CollisionCollectorTraitsCastRay, CollisionCollectorTraitsCastShape, CollisionCollectorTraitsCollideShape
- `CollisionCollectorImpl.h`: AllHitCollisionCollector, AnyHitCollisionCollector, ClosestHitCollisionCollector, ClosestHitPerBodyCollisionCollector
- `CollisionDispatch.h`: CollisionDispatch
- `CollisionGroup.h`: CollisionGroup
- `ContactListener.h`: ContactListener, ContactManifold, ContactSettings
- `EstimateCollisionResponse.h`: CollisionEstimationResult
- `GroupFilter.h`: GroupFilter
- `GroupFilterTable.h`: GroupFilterTable
- `InternalEdgeRemovingCollector.h`: InternalEdgeRemovingCollector, Voided
- `NarrowPhaseQuery.h`: NarrowPhaseQuery
- `NarrowPhaseStats.h`: NarrowPhaseStat, TrackNarrowPhaseCollector, TrackNarrowPhaseStat
- `ObjectLayer.h`: DefaultObjectLayerFilter, ObjectLayerFilter, ObjectLayerPairFilter, SpecifiedObjectLayerFilter
- `ObjectLayerPairFilterMask.h`: ObjectLayerPairFilterMask
- `ObjectLayerPairFilterTable.h`: ObjectLayerPairFilterTable
- `PhysicsMaterial.h`: PhysicsMaterial
- `PhysicsMaterialSimple.h`: PhysicsMaterialSimple
- `RayCast.h`: RRayCast, RayCast, RayCastSettings, RayCastT
- `ShapeCast.h`: RShapeCast, ShapeCast, ShapeCastResult, ShapeCastSettings, ShapeCastT
- `ShapeFilter.h`: ReversedShapeFilter, ShapeFilter
- `SimShapeFilter.h`: SimShapeFilter
- `SimShapeFilterWrapper.h`: SimShapeFilterWrapper
- `TransformedShape.h`: TransformedShape

## Jolt/Physics/Collision/BroadPhase

- `BroadPhase.h`: BroadPhase, UpdateState
- `BroadPhaseBruteForce.h`: BroadPhaseBruteForce
- `BroadPhaseLayer.h`: BroadPhaseLayer, BroadPhaseLayerFilter, BroadPhaseLayerInterface, DefaultBroadPhaseLayerFilter, ObjectVsBroadPhaseLayerFilter, SpecifiedBroadPhaseLayerFilter
- `BroadPhaseLayerInterfaceMask.h`: BroadPhaseLayerInterfaceMask, Mapping
- `BroadPhaseLayerInterfaceTable.h`: BroadPhaseLayerInterfaceTable
- `BroadPhaseQuadTree.h`: BroadPhaseQuadTree, LayerState, UpdateStateImpl
- `BroadPhaseQuery.h`: BroadPhaseQuery
- `ObjectVsBroadPhaseLayerFilterMask.h`: ObjectVsBroadPhaseLayerFilterMask
- `ObjectVsBroadPhaseLayerFilterTable.h`: ObjectVsBroadPhaseLayerFilterTable
- `QuadTree.h`: AddState, AtomicNodeID, Node, NodeID, QuadTree, RootNode, Stat, Tracking, UpdateState

## Jolt/Physics/Collision/Shape

- `BoxShape.h`: BoxShape, BoxShapeSettings
- `CapsuleShape.h`: CapsuleShape, CapsuleShapeSettings
- `CompoundShape.h`: CompoundShape, CompoundShapeSettings, SubShape, SubShapeSettings
- `CompoundShapeVisitors.h`: CompoundShape
- `ConvexHullShape.h`: ConvexHullShape, ConvexHullShapeSettings, Face, Point
- `ConvexShape.h`: ConvexShape, ConvexShapeSettings, Support, SupportBuffer
- `CylinderShape.h`: CylinderShape, CylinderShapeSettings
- `DecoratedShape.h`: DecoratedShape, DecoratedShapeSettings
- `EmptyShape.h`: EmptyShape, EmptyShapeSettings
- `GetTrianglesContext.h`: GetTrianglesContextMultiVertexList, GetTrianglesContextVertexList, Part, Triangle
- `HeightFieldShape.h`: HeightFieldShape, HeightFieldShapeSettings, RangeBlock
- `MeshShape.h`: MeshShape, MeshShapeSettings
- `MutableCompoundShape.h`: Bounds, GetIntersectingSubShapesVisitorMC, MutableCompoundShape, MutableCompoundShapeSettings
- `OffsetCenterOfMassShape.h`: OffsetCenterOfMassShape, OffsetCenterOfMassShapeSettings
- `PlaneShape.h`: PlaneShape, PlaneShapeSettings
- `PolyhedronSubmergedVolumeCalculator.h`: Point, PolyhedronSubmergedVolumeCalculator
- `RotatedTranslatedShape.h`: RotatedTranslatedShape, RotatedTranslatedShapeSettings
- `ScaledShape.h`: ScaledShape, ScaledShapeSettings
- `Shape.h`: GetTrianglesContext, Shape, ShapeFunctions, ShapeSettings, Stats
- `SphereShape.h`: SphereShape, SphereShapeSettings
- `StaticCompoundShape.h`: GetIntersectingSubShapesVisitorSC, Node, StaticCompoundShape, StaticCompoundShapeSettings
- `SubShapeID.h`: SubShapeID, SubShapeIDCreator
- `SubShapeIDPair.h`: SubShapeIDPair
- `TaperedCapsuleShape.h`: TaperedCapsuleShape, TaperedCapsuleShapeSettings
- `TaperedCylinderShape.h`: TaperedCylinderShape, TaperedCylinderShapeSettings
- `TriangleShape.h`: TriangleShape, TriangleShapeSettings

## Jolt/Physics/Constraints

- `CalculateSolverSteps.h`: CalculateSolverSteps, DummyCalculateSolverSteps
- `ConeConstraint.h`: ConeConstraint, ConeConstraintSettings
- `Constraint.h`: Constraint, ConstraintSettings
- `ConstraintManager.h`: ConstraintManager
- `ContactConstraintManager.h`: CachedBodyPair, CachedContactPoint, CachedManifold, ContactAllocator, ContactConstraint, ContactConstraintBase, ContactConstraintManager, ManifoldCache, WorldContactPoint
- `DistanceConstraint.h`: DistanceConstraint, DistanceConstraintSettings
- `FixedConstraint.h`: FixedConstraint, FixedConstraintSettings
- `GearConstraint.h`: GearConstraint, GearConstraintSettings
- `HingeConstraint.h`: HingeConstraint, HingeConstraintSettings
- `MotorSettings.h`: MotorSettings
- `PathConstraint.h`: PathConstraint, PathConstraintSettings
- `PathConstraintPath.h`: PathConstraintPath
- `PathConstraintPathHermite.h`: PathConstraintPathHermite, Point
- `PointConstraint.h`: PointConstraint, PointConstraintSettings
- `PulleyConstraint.h`: PulleyConstraint, PulleyConstraintSettings
- `RackAndPinionConstraint.h`: RackAndPinionConstraint, RackAndPinionConstraintSettings
- `SixDOFConstraint.h`: SixDOFConstraint, SixDOFConstraintSettings
- `SliderConstraint.h`: SliderConstraint, SliderConstraintSettings
- `SpringSettings.h`: SpringSettings
- `SwingTwistConstraint.h`: SwingTwistConstraint, SwingTwistConstraintSettings
- `TwoBodyConstraint.h`: TwoBodyConstraint, TwoBodyConstraintSettings

## Jolt/Physics/Constraints/ConstraintPart

- `AngleConstraintPart.h`: AngleConstraintPart
- `AngularFrictionConstraintPart.h`: AngularFrictionConstraintPart, AngularFrictionConstraintPart1, AngularFrictionConstraintPart2
- `AxisConstraintPart.h`: AxisConstraintPart
- `ContactConstraintPart.h`: ContactConstraintPart, ContactConstraintPart1, ContactConstraintPart2
- `DualAxisConstraintPart.h`: DualAxisConstraintPart
- `GearConstraintPart.h`: GearConstraintPart
- `HingeRotationConstraintPart.h`: HingeRotationConstraintPart
- `IndependentAxisConstraintPart.h`: IndependentAxisConstraintPart
- `PointConstraintPart.h`: PointConstraintPart
- `RackAndPinionConstraintPart.h`: RackAndPinionConstraintPart
- `RotationEulerConstraintPart.h`: RotationEulerConstraintPart
- `RotationQuatConstraintPart.h`: RotationQuatConstraintPart
- `SpringPart.h`: SpringPart
- `SwingTwistConstraintPart.h`: SwingTwistConstraintPart

## Jolt/Physics/Hair

- `Hair.h`: DrawSettings, Hair, LeafShape, UpdateContext
- `HairSettings.h`: Gradient, GradientSampler, GridSampler, HairSettings, Material, RStrand, RVertex, SStrand, SVertex, SVertexInfluence, SkinPoint, SkinWeight
- `HairShaders.h`: HairShaders

## Jolt/Physics/Ragdoll

- `Ragdoll.h`: AdditionalConstraint, Part, Ragdoll, RagdollSettings

## Jolt/Physics/SoftBody

- `SoftBodyContactListener.h`: SoftBodyContactListener, SoftBodyContactSettings
- `SoftBodyCreationSettings.h`: SoftBodyCreationSettings
- `SoftBodyManifold.h`: SoftBodyManifold
- `SoftBodyMotionProperties.h`: CollidingSensor, CollidingShape, LeafShape, RodState, SkinState, SoftBodyMotionProperties
- `SoftBodyShape.h`: SoftBodyShape
- `SoftBodySharedSettings.h`: ClosestKinematic, DihedralBend, Edge, Face, InvBind, LRA, OptimizationResults, RodBendTwist, RodStretchShear, SkinWeight, Skinned, SoftBodySharedSettings, UpdateGroup, Vertex, VertexAttributes, Volume
- `SoftBodyUpdateContext.h`: SoftBodyUpdateContext
- `SoftBodyVertex.h`: SoftBodyVertex

## Jolt/Physics/Vehicle

- `MotorcycleController.h`: MotorcycleController, MotorcycleControllerSettings
- `TrackedVehicleController.h`: TrackedVehicleController, TrackedVehicleControllerSettings, WheelSettingsTV, WheelTV
- `VehicleAntiRollBar.h`: VehicleAntiRollBar
- `VehicleCollisionTester.h`: VehicleCollisionTester, VehicleCollisionTesterCastCylinder, VehicleCollisionTesterCastSphere, VehicleCollisionTesterRay
- `VehicleConstraint.h`: VehicleConstraint, VehicleConstraintSettings
- `VehicleController.h`: VehicleController, VehicleControllerSettings
- `VehicleDifferential.h`: VehicleDifferentialSettings
- `VehicleEngine.h`: VehicleEngine, VehicleEngineSettings
- `VehicleTrack.h`: VehicleTrack, VehicleTrackSettings
- `VehicleTransmission.h`: VehicleTransmission, VehicleTransmissionSettings
- `Wheel.h`: Wheel, WheelSettings
- `WheeledVehicleController.h`: WheelSettingsWV, WheelWV, WheeledVehicleController, WheeledVehicleControllerSettings

## Jolt/Renderer

- `DebugRenderer.h`: Geometry, JPH_DEBUG_RENDERER_EXPORT, LOD, SwingConeLimits, SwingPyramidLimits, TaperedCylinder, Vertex
- `DebugRendererPlayback.h`: JPH_DEBUG_RENDERER_EXPORT
- `DebugRendererRecorder.h`: BatchImpl, Frame, GeometryBlob, JPH_DEBUG_RENDERER_EXPORT, LineBlob, TextBlob, TriangleBlob
- `DebugRendererSimple.h`: BatchImpl, JPH_DEBUG_RENDERER_EXPORT

## Jolt/Shaders

- `ShaderCore.h`: JPH_Float3Buffer, JPH_RWFloat3Buffer

## Jolt/Skeleton

- `SkeletalAnimation.h`: AnimatedJoint, JointState, Keyframe, SkeletalAnimation
- `Skeleton.h`: Joint, Skeleton
- `SkeletonMapper.h`: Chain, Locked, Mapping, SkeletonMapper, Unmapped
- `SkeletonPose.h`: DrawSettings, SkeletonPose

## Jolt/TriangleSplitter

- `TriangleSplitter.h`: Range, Stats, TriangleSplitter
- `TriangleSplitterBinning.h`: Bin, TriangleSplitterBinning
- `TriangleSplitterMean.h`: TriangleSplitterMean
