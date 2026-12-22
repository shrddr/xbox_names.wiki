```
MemoryAllocator
├── ArenaAllocator
├── BlockHeapAllocator
├── BucketSlotAllocator
├── CountingAllocator
├── ExternalRangeAllocator
├── FallbackAllocator
├── FixedBufferAllocator
│   └── SmallBlockAllocator
│       ├── SmallBlockAllocator16
│       └── SmallBlockAllocator8
├── GameVirtualProxyAllocator
├── GpuGamePhysicalHeap
├── LinearAllocator
│   └── AtomicLinearAllocator
├── LockedAllocator
├── MultiAllocator
├── NetAllocator
├── NullAllocator
├── PagedSizeClassAllocator
├── StackAllocator
├── TaggedBlockHeapAllocator
├── ThreadScratchAllocator
└── ThreadStackAllocatorProxy
```

```
fwRefAwareBase
└── fwExtensibleBase
    └── fwEntity
        └── CEntity
            ├── CBuilding
            │   ├── CInteriorInst
            │   └── CPortalInst
            ├── CDynamicEntity
            │   ├── CObject
            │   ├── CPed
            │   └── CVehicle
            │       ├── CTrain
            │       │   └── CTrainEngine
            │       │       └── CTrainCart
            │       ├── CVehicleBikeBoat
            │       └── CVehicleCarLike
            │           ├── CVehiclePlane
            │           └── CVehicleRotorBase
            │               └── CVehicleRotor
            ├── CEntityBatchBase
            │   ├── CEntityBatch
            │   └── CGrassBatch
            ├── CLightEmitterEntity
            ├── CLightEntity
            ├── CPtFxSortedEntity
            └── CVehicleGlassComponentEntity
```

```
pgBase
├── CameraSpringBank
├── fragJoint
│   └── fragJointWithLimits
├── fragJointData
├── fragType
├── fwuiFlowBlock
├── fwuiStateBase
│   ├── State3B063953
│   ├── StateDispatchScriptEvent
│   └── StatePauseRenderPhase
├── grcVertexBufferArrayResource
├── pgBaseRefCounted
│   ├── MotionFeatureSchema
│   ├── crJointData
│   └── crSkeletonData
├── pgDictionary
├── pgDictionary<grcTexture>
├── pgDictionary<gtaDrawable>
├── pgDictionary<pgBase>
├── pgDictionary<pgBaseRefCounted>
├── pgMappedPayload
├── pgMappedPayloadHolder
├── phArchetype
│   └── phArchetypePhys
│       └── phArchetypeDamp
├── phBound
│   ├── phBoundBox
│   ├── phBoundCapsule
│   ├── phBoundComposite
│   ├── phBoundCylinder
│   ├── phBoundDisc
│   ├── phBoundHeightfield
│   ├── phBoundPlane
│   ├── phBoundPolyhedron
│   │   └── phBoundGeometry
│   │       └── phBoundBVH
│   ├── phBoundRing
│   ├── phBoundSphere
│   ├── phBoundTaperedCapsule
│   └── phBoundTriangle
└── rmcDrawableBase
    └── rmcDrawable
        ├── fragDrawable
        └── gtaDrawable
```

```
RenderDrawableBase
└── RenderDrawable
    ├── RenderDrawableBasic
    │   ├── RenderDrawableMode2
    │   ├── RenderDrawableMode12
    │   └── RenderDrawableMode14
    ├── RenderDrawableDynamic
    │   ├── RenderDrawableMode3
    │   ├── RenderDrawableMode18
    │   └── RenderDrawableMode20
    ├── RenderDrawableFrag
    │   ├── RenderDrawableDynamicFrag
    │   │   ├── RenderDrawableDynamicFragEx
    │   │   │   ├── RenderDrawableMode17Base
    │   │   │   │   └── RenderDrawableMode17
    │   │   │   └── RenderDrawablePaintedFrag
    │   │   │       ├── CVehicleDrawHandler
    │   │   │       └── RenderDrawableMode16
    │   │   ├── RenderDrawableMode10
    │   │   ├── RenderDrawableMode15
    │   │   └── RenderDrawableMode19
    │   └── RenderDrawableMode11
    ├── RenderDrawableGeometry
    │   ├── CPedDrawHandler
    │   └── RenderDrawableMode21
    ├── RenderDrawableMode9
    ├── RenderDrawableMode22
    ├── RenderDrawableMode23
    ├── RenderDrawableMode24
    ├── RenderDrawableMode25
    └── RenderDrawableUpload
        ├── CEntityBatchDrawHandler
        │   └── RenderDrawableModelShared
        └── CGrassBatchDrawHandler
```

```
StreamingModule
├── fwAssetStore<Anim, AnimDef>
│   └── RefCountedAssetStore<Anim, AnimDef>
│       └── AnimStore
├── fwAssetStore<Clip, ClipDef>
│   └── RefCountedAssetStore<Clip, ClipDef>
│       └── ClipStore
├── fwAssetStore<Motion, MotionDef>
│   └── RefCountedAssetStore<Motion, MotionDef>
│       └── MotionAssetStore<Motion, MotionDef>
│           └── MotionStoreBase
│               └── MotionStore
├── fwAssetStore<MotionMatcher, MotionMatcherDef>
│   └── RefCountedAssetStore<MotionMatcher, MotionMatcherDef>
│       └── MotionAssetStore<MotionMatcher, MotionMatcherDef>
│           └── MotionMatcherStore
├── fwAssetStore<Fwdb>
│   └── FileAssetStore<Fwdb>
│       └── FwdbStore
├── fwAssetStore<HeightMap>
│   └── FileAssetStore<HeightMap>
│       └── HeightMapStore
├── fwAssetStore<ImageMask>
│   └── FileAssetStore<ImageMask>
│       └── ImageMaskStore
├── fwAssetStore<NetworkDef, NetworkDefDef>
│   └── FileAssetStore<NetworkDef, NetworkDefDef>
│       └── NetworkDefStore
├── fwAssetStore<AnimScriptData>                                 └── AnimScriptDataStore
├── fwAssetStore<BvhDrawable>                                    └── BvhDrawableStore
├── fwAssetStore<BvhFragment>                                    └── BvhFragmentStore
├── fwAssetStore<CScaleformMovieObject, ScaleformDef>            └── ScaleformStore
├── fwAssetStore<ComputeGraph>                                   └── ComputeGraphStore
├── fwAssetStore<ComputeGraphConstants>                          └── ComputeGraphConstantsStore
├── fwAssetStore<ComputeScheme>                                  └── ComputeSchemeStore
├── fwAssetStore<FacialIdentity>                                 └── FacialIdentityStore
├── fwAssetStore<FacialTangentSpaceLut>                          └── FacialTangentSpaceLutStore
├── fwAssetStore<FrameFilterDictionary, FrameFilterDictionaryDef>└── fwFrameFilterDictionaryStore
├── fwAssetStore<JointLimitDict, JointLimitDictDef>              └── JointLimitDictStore
├── fwAssetStore<Rig>                                            └── RigStore
├── fwAssetStore<Script, ScriptDef>                              └── ScriptStore
├── fwAssetStore<SecMotionAssetMap>                              └── SecMotionAssetMapStore
├── fwAssetStore<SecondaryMotionResource>                        └── SecMotionStore
├── fwAssetStore<crPoseMatcher>                                  └── PoseMatcherStore
├── fwAssetStore<fragType>                                       └── fwFragmentStore
├── fwAssetStore<fwMapDataContents, fwMapDataDef>                └── fwMapDataStore
├── fwAssetStore<fwMapTypesContents, fwMapTypesDef>              └── fwMapTypesStore
├── fwAssetStore<fwMetaDataFile, MetaDataDef64>                  └── MetaDataStore64
├── fwAssetStore<fwMetaDataFile, fwMetaDataDef>                  └── fwMetaDataStore
├── fwAssetStore<grcTextureDictionary>                           └── fwTxdStore
├── fwAssetStore<grcVertexBufferArrayResource>                   └── StreamVertexStore
├── fwAssetStore<gtaDrawable>                                    └── fwDrawableStore
├── fwAssetStore<gtaDrawableDictionary>                          └── fwDwdStore
├── fwAssetStore<gtaDrawableDictionary, BvhDwdDef>               └── fwBvhDwdStoreWrapper
├── fwAssetStore<phBound>                                        └── CStaticBoundsStore
├── fwAssetStore<ptxFxList, PtFxAssetDef>                        └── PtFxAssetStore
├── ArchiveStore            // not an fwAssetStore
└── fwDummyStore            // not an fwAssetStore
```