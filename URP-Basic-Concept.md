# Unity可编程渲染管线基本概念

先列一下总结出来的大致框架

## 1.三个管线的概念:

- SRP - ScriptableRenderPipeline
    - URP - UniversalRenderPipeline
    - HDRP - HighDefinitionRenderPipeline


SRP表示可编程渲染管线，是Unity2018中引入的框架。[官方文档入口](https://docs.unity3d.com/Manual/ScriptableRenderPipeline.html)

URP为Unity官方基于SRP框架实现的一套通用渲染管线。[官方文档入口](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.5/manual/index.html)

HDRP为Unity官方基于SRP框架实现的针对高端平台的一套渲染管线。[官方文档入口](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.1/manual/index.html)


## 2. SRP基本流程

- 配置`RenderPipelineAsset`
- 从`RenderPipelineAsset`创建`RenderPipeline`
- 执行`RenderPipeline`的`Render`方法

[传送门:自定义RenderPipelineAsset](https://github.com/wlgys8/URPLearn/wiki/SRP-Custom)

## 3. URP基本流程

- `UniversalRenderPipeline.Render`流程分析
- `RenderCameraStack`分析
- `RenderSingleCamera`分析
- 摄像机裁剪相关
- `ForwardRenderer`流程分析

[传送门:UniversalRenderPipeline源码解读](https://github.com/wlgys8/URPLearn/wiki/URP-Source)
