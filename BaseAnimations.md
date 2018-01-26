Welcome to the AnimationUtils wiki!

AnimationUtils 是基于CoreAnimation框架，结合链式编程思想整合的动画工具库。将基本动画（位移、透明度、缩放、旋转、贝塞尔路径）封装成一个个独立的方法，通过链式编程自由组合，方便实现复杂类型的动画。

# 主要文件

 * RKAnimations.swift
 * RKBaseAnimation.swift

# 简单使用

       self.testView.rk_addAnimations { (animation) in
        
            let scaleRate = RKRate(fromRate: 1.0, toRate: 2.0)
            let rotation = RKAngle(fromAngle: .pi, toAngle: .pi*4)

            let _ = animation.scaleRate(rate: scaleRate, duration: 2.0).rotation(angle: rotation, duration: 2.0)
        }

# 基本动画

* 位移动画

            let point = RKPoint(fromPoint: self.testView.layer.position, toPoint: CGPoint(x: 100, y: 400))
            let _ = animation.toPoint(point: point, duration: 4.0)

* 透明度
