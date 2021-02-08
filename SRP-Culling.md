# SRP Culling

SRP内置了裁剪API。 通过对每个摄像机执行[ScriptableRenderContext.Cull](https://docs.unity3d.com/ScriptReference/Rendering.ScriptableRenderContext.Cull.html)，可以得到一个[CullingResults](https://docs.unity3d.com/ScriptReference/Rendering.CullingResults.html)对象。

CullingResults包含了经相机视锥裁剪后，可见的场景物体、灯光，反射探针等数据。 这些数据可以提供给管线中后续的渲染任务。

参考CullingResults的字段，可以有更详细的了解 - [Api文档](https://docs.unity3d.com/ScriptReference/Rendering.CullingResults.html)


下面挑几个说以下:

## 灯光裁剪

- visibleLights	- Array of visible lights.

    SRP将摄像机范围可见的灯光信息，都保存在了这个数组中。

- GetLightIndexMap() 


     Array of indices that map from VisibleLight indices to internal per-object light list indices.

    SRP在裁剪计算中，为场景中每个物体，单独保存了对其产生影响的灯光索引列表。 在渲染阶段，可以拿这个索引，去visibleLights里获取灯光信息。 每个物体，最多受8个灯光影响。
    例如场景中有1,2,3 三盏灯光，有A、B两个物体。

    那么visibleLights的数组大小为3，保存了三盏灯的详细信息。

    假设灯光1,2影响到A， 灯光2,3影响到B。

    那么GetLightIndexMap()返回的索引数组大致应该为（没有验证过，只是猜测）
    ```
    [
        2,1,2, //影响物体A的灯光索引，第一个数字为灯光数量，后两个数字为索引下标
        2,2,3 //影响物体B的灯光索引
    ]
    ```

    这些灯光信息，在渲染阶段，最终会输出到Shader中作为变量，参考`UnityShaderVariants.cginc`中的定义:

    ```cg
    CBUFFER_START(UnityLighting)

    ....
    half4 unity_LightColor[8];
    float4 unity_LightPosition[8]; 
    half4 unity_LightAtten[8];
    ....

    CBUFFER_END
    ```


## 物体裁剪

物件裁剪并没有暴露出相关的字段。 按照文档的意思，我们拿到CullingResults之后，直接用在[ScriptableRenderContext.DrawRenderers](https://docs.unity3d.com/ScriptReference/Rendering.ScriptableRenderContext.DrawRenderers.html)进行渲染就可以了。


