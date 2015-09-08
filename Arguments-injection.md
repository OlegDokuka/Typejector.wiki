# Inject arguments 

In this article we consider how to inject argument into constructor or method.

Lets look at this example:

```typescript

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

    private ownNoiser:SimpleNoiser;

    constructor(@inject(SimpleNoiser) externalNoiser) {
        console.assert(externalNoiser);

        this.ownNoiser = externalNoiser;
    }

    doWork() {
        this.ownNoiser.makeNoise();
    }
}


context = Typejector.getContext();
noiseMaker = context.getBean<NoiseMakerClass>(NoiseMakerClass);

noiseMaker.doWork();

```

this example are similar to old one that we have considered in [Getting Started](https://github.com/OlegDokuka/Typejector/wiki/Getting-Started) section, but here we got our noiser as constructor parametr.

As you can see, Typejector also use @inject decorator to aware required element to our NoiseMaker class.

In this manner we can inject some value into the method:

```typescript 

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

    private ownNoiser:SimpleNoiser;

    setNoiser(@inject(SimpleNoiser) externalNoiser) {
        console.assert(externalNoiser);

        this.ownNoiser = externalNoiser;
    }

    doWork() {
        this.ownNoiser.makeNoise();
    }
}


context = Typejector.getContext();
noiseMaker = context.getBean<NoiseMakerClass>(NoiseMakerClass);

noiseMaker.doWork();

```

Method setNoiser would be called once during instance initialization phase.