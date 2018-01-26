Welcome to the AnimationUtils wiki!

AnimationUtils 是基于CoreAnimation框架，结合链式编程思想正好的动画工具库。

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
