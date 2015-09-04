# Getting Started

This example show how to use _Typejector_. It helps you understand how to add class to DI container and then inject it to another one class. 


``` typescript

///<reference path="../../Typejector/Compiled/typejector.d.ts"/>

import injection = Typejector.Annotation.injection;
import inject = Typejector.Annotation.inject;

let context:Typejector.Component.Context.Context,
    noiseMaker:NoiseMakerClass;

@injection
class SimpleNoiser {
    stringField:string = "SimpleClass";

    makeNoise():void {
        alert(`Noise from ${this.stringField}`);
    }
}
@injection
 class NoiseMakerClass {
    @inject(SimpleNoiser) ownNoiser:SimpleNoiser = undefined;

    doWork() {
        this.ownNoiser.makeNoise();
    }
}


context = Typejector.getContext();
noiseMaker = context.getBean<NoiseMakerClass>(NoiseMakerClass);

noiseMaker.doWork();

```

As you can see add class to the system and then inject it to another class or instantiate it are easy work. 