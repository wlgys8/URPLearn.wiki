# UniformScale

UniformScale翻译成中文的字面意思是`一致性缩放`。

即当坐标轴的x,y,z缩放比例一致时，我们称为uniform scale。反之则为non-uniform scale.

那么non-uniform scale会带来什么问题呢？

# Non-Uniform Scale对向量关系的影响

最重要的影响应该是导致向量之间的角度关系被破坏。 这个在数学上不难理解：

例如我们有两个向量$(x_0,y_0)$和$(x_1,y_1)$，它们互相垂直。

于是它们满足式子:

$x_0x_1 + y_0y_1=0$

当我们将坐标乘以一个缩放系数(a,b),其中a != b,

那么以上两个向量就会变成$(ax_0,by_0)$和$(ax_1,by_1)$

其点乘为: $a^2x_0x_1 + b^2y_0y_1$, 显然不等于0。

于是向量的垂直关系在non-uniform scale之后就被破坏了。

<img src="https://learnopengl.com/img/lighting/basic_lighting_normal_transformation.png">


# 渲染中的引起的问题

向量角度关系的破坏，会在渲染计算中引起严重的问题。考虑我们有一个模型，在模型空间中，法线垂直于平面。假如我们将模型进行non-uniform scale，那么当法线变换到世界坐标系中时，这种垂直关系就会被破坏，于是后续一切基于法线的光照计算就会出现问题。

垂直关系破坏后引起错误的光照计算效果:

<img src="https://catlikecoding.com/unity/tutorials/scriptable-render-pipeline/reflections/non-uniform-scaling/incorrect-shading.png">

VS修正法线角度后，正确的光照计算效果:

<img src="https://catlikecoding.com/unity/tutorials/scriptable-render-pipeline/reflections/non-uniform-scaling/correct-shading.png">

我们自然希望进行non-uniform scale之后，法线依旧垂直模型平面。为了解决这个问题，我们需要为法线单独分配一个ObjectToWorld的变换矩阵。下面给出这个矩阵的推导过程。


# MatrixObjectToWorldNormal推导

假设v1和v2为模型空间中的两个顶点，令v = v1 - v2，n为与其垂直的法线。它们在模型空间中满足: dot(v,n) = 0

假设顶点从模型空间到世界空间的变换矩阵为M，v1和v2变换到世界坐标后为w1和w2，于是:

```
w1 = M * v1
w2 = M * v2
w = w1 - w2 = M(v1 - v2) = M * v
```

我们期望得到一个向量变换矩阵P，将法线变换到世界坐标系后，依旧与w满足垂直关系，即:

$dot(P*n,M*v) = 0$


向量的点乘，实际可以改写为转置矩阵的乘法形式如下:

$dot(a,b)=a^T*b$

因此

$$
\begin{aligned}
dot(P*n,M*v) &=  (P*n)^T(M*v) \\
&= n^T*P^T*M*v
\end{aligned}

$$

已知:

$$
dot(n,v)=n^T*v = 0
$$

因此我们只要令$P^T*M=E$即可，由此可以推导出$P=(M^{-1})^T$

在实际应用中，由于:

$(P*n)^T=((M^{-1})^Tn)^T=n^TM^{-1}$

因此我们可以用向量右乘$M^{-1}$来达到同等的效果，这样就避免了转置运算。


# URP中的实际应用

如果你看过URP shader的源码，可以在SpaceTransform.hlsl中，看到TransformObjectToWorldNormal的函数实现如下:

```hlsl
// Transforms normal from object to world space
float3 TransformObjectToWorldNormal(float3 normalOS)
{
#ifdef UNITY_ASSUME_UNIFORM_SCALING
    return TransformObjectToWorldDir(normalOS);
#else
    // Normal need to be multiply by inverse transpose
    return SafeNormalize(mul(normalOS, (float3x3)GetWorldToObjectMatrix()));
#endif
}

real3 TransformObjectToWorldDir(real3 dirOS)
{
    // Normalize to support uniform scaling
    return SafeNormalize(mul((real3x3)GetObjectToWorldMatrix(), dirOS));
}
```

其中`UNITY_ASSUME_UNIFORM_SCALING`这个宏定义就是字面意思，即假定物体缩放是一致性的的情况下，走左乘矩阵方式 : $M*n$。 非一致性缩放的情况下，走右乘矩阵方式 : $n*M^{-1}$


