Welcome to the AnimationUtils wiki!

# Content

 * RKAnimations.swift
 * RKBaseAnimation.swift

# Quick Start

       self.redView.rk_addAnimations { (animation) in
        
            let scaleRate = RKRate(fromRate: 1.0, toRate: 2.0)
            let rotation = RKAngle(fromAngle: .pi, toAngle: .pi*4)

            let _ = animation.scaleRate(rate: scaleRate, duration: 2.0).rotation(angle: rotation, duration: 2.0)
        }