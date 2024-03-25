## 🧑‍🏫 Prerequisites

This note assumes you are familiar with [previous research on animating RSC charts](https://coding-walrus.notion.site/Animating-React-Spectrum-Charts-3321432db8e14048b2ab62d09466007c).  

## 📈 Data Value animations

The developer explored two approaches for data value animations:

### Vega Scale Easing
The previous research explored using Vega scales for animation easing.  While this approach works for basic easing, it .  One other drawback is that adding scales actually takes more code than the more powerful alternative.

### Drawbacks of Vega Scale Easing
* doesn't let us use conditionals or complex math for easing functions
* scales are approximating easing functions, and those approximations aren't as smooth visually as the real function TODO add demo
* actually takes more code than the next option

### Linear Timer with As-Needed Easing Multiplication
In this approach, the animation timer acts as a linear source of truth for time progression.  Then, the timer value is mathematically transformed inside each specific animation mark.

[Here is a Vega editor instance with an example of this approach!](https://vega.github.io/editor/#/url/vega/N4Ig7glgJgLgFiAXADgAyoDQjgUwgczhiQBZ0soBDGSpAbVADtKBbHJEGgIwBt2sAbpR4BXHAGd6oKjBwwIbJAEYAbCoDsyAJyo06ciAAOAewiNiiEoOFjlAJl1ZxOAE4QJHJSAC+GadTkFdkRVDS11dQd9TCNTcyQAVmtRYKUAZlQtJ1d3SUQQL19-WXlFELU0FTSVaJiTMwsldWTbcq0skGc3D3zCvxAZQLLQ5CUE2oN6+MQHFuC7dRI07O68gp9+wdLUirtqsmisKYs7JTmkPfGV3M8N4qGdlWQ0uzs9fSO4k7tzmcrrnrrIoDALbZQVMhaKIfWINC5JEBCFLKLQvAFrQoAXSwMBclEY4gAZsYXCwpJwAJ6GYKcIIiRgQYhYQnuHhQDhbIIgLD0xl5OggCk4SgubkgFjGcwICgBMVwYwiFySLAsMwiWSSbEgSj8kElIKoMWctheTHeM1a8QEZg8flMVg07YuABqNn4iLdHENWEl5JwAhw5jWTuAqm8YpEhkGHFVjAAFGcAARO10pRMAakTCcTAHpEzUAJQFnwWlUigDWdpAzDKIB4ZndMCpNPrjHdhJcxjJiGKtHy3D4GxADVclAAxvIA0hCcJnFhA2PjFBgqBA7JRT3OrjjOWVx7kfkXPguAmkomlKMMOfFsXfCAAB5IUDiMfCGn3gAqXOZrPZ+WNOCGt4d6RtGm4Uk+nSvoO+QUgAMg2Ipila+A2hy1AiCwAB0SJiImABUWZKImAC0iYmGA2ZkSmbpXmkRY+MB5pONBPQMNWDocJ+36UtSHBglgeKMPgNKQLA0oDF2lBmJBMh9pwlC8O2v66gBhpmkclBQFAZj4EgLzAjWNLwYhoo4s2HCtsKZkgEJIkcLgBBEEaUkyZucn8Ypg4-jgbK6rh7AadWEBjsEuJiFgABerjGEg4U4Mx2r3mxz6sVxX6KD63TTCAXDGDAMBdmK+BuH+M62jgOIhZWcUuBFtIwDBIAZe6PCKb5ACC9aoRwoXmK4YptVwvkAGKSjAADqeCEBY1Ykiwwh3FBb4cCZbZIVl7g5XwhJMiAJXQLV9XyGONWIOVc60qdADCCrTM+1qLfk6hDvIjU0gAql0yp1u1PAAEI6r5DYxtAUDeb9w08GN5hTU5s2MPNi1YENvl5PF86MIuy6QajtqQaBsqbrI94WA9qFPXqmE4Z6TF3lArmMNOs6VZJC1mBN0DwBciWLowLJ6ZulD3hAeSgAdUC3TwJIcEeJ57JgiYK1eCvFijf0w7NWnGMNJFjnw+JXgA5AAygqLihYmJv4uIiYAAqdkbV4kZQhiGHwJHiBS4iyCwV7-a25YALLjib3u+5rxsmzg+DGDgiYfQAkk7iYAEo6-lxhXh9XD0jAIjGx+Lg4LnY64DAiZBybKdG3BIhjtAlCJgA4kJy4p+INuezkhKDRr40mxA0XKFYkOjeNcMzRwiOksjY88HbWk6cJSDIOrUMAPIBi4bWGEdrN49HhgitQEC+jMMR41LMuHsecZpFYiYP3RJBq1d5bXxutl36cyxK+kKt0hvxOuWdO9I-wY3foPYeKAqo3VdrLO67I4Hlk5uJZQVV3qf1lnfZ+T9H4P2AYyPgmsODa11vrYUjAo7m0ttbAk9tHbO1du7HAntw44D9omAOZhg6hw4SwSOiZTYxzjgnZOV5055UKtnXO5gC7CKLiXeu5dK7V2NnXBuVAW5txwB3LuXQIC90wSQgeQ9UijzeqY2G01nL5DymyMUVicCL20rpcEd5haiwAJq4z+ghVUjQ0B3jsnuV8shY4uAgogAUctTxXgvEmJor8xRxJUI-dQisHB2DfnEuwJAVAJLSH-JouSf6vCvCoJJGQykniUHYQp540RK3GLUhMShH6vEfkoVAKg2mzHPBUpWSw2lKDGHRNe-8lD9OaUoLQkzUD9NQH-VEV5FmpLvorDpKz6IbLqcgSZew-4kC0G0nQCSVBZBaeswSd85k-ETAkRpDgUm3PliQM8PTmjnmeP0hIZ5XiNIKcWIKXBxzlhKkg-iQlxDH2LvELAIoxyQRZDwHgOC6mfMvNeFJnji59lAKi9Ft9MUJOxckt+xhj4NybEgVAWFkB3ispBH2nZdxoO5jMJw25dwYviT8pJN4hzH05c+HlNI4njIFQkoVIScAThZeKjlCBEAxFZTuCVdyrhK16SrBIuyfxor5VKxJMrcWCREDBMVbLNUnkVvat+6r2VcxVXYO84g4Cuz3E621-LTU4tvE4CkLAHGKptcqi4ThzHKAMES41WLBXms4DgUmKKIBGpJffAh2a37EhyuQthlDDbCLNoqOhNtGHGBTi7N2HsvY+04f7QOIcxxhwbYI8aUdRHxyTinKRmdZF5wUUbJRpdVFVxrpoxuOj8TtyvJ3Ak3c3DGJAHmmA0CLF3mcZBYwhJCTOEaDENdZCGYUINtQkttD470Ntg7KtzDa1sPrb7JtvCW1tojp2kt3bxF9ozjIhOcj86F2LmOuQajJ312na3Wdej50GJ7mKNdG7lBrxAIuaWX84l4Jw7izx6pjBWhgaAJsfF8gsj2nzGgZg1jHzcSvQSEho2IHineMFp1IXgOhTbOFa4fBAA)

The following code is the most important part of the spec:
```json
"signals": [
  {
    "name": "timerValue",
    "value": "0",
    "on": [{"events": "timer{16}", "update": "min(1, timerValue + (1 / 60))"}] // 1 second timer duration (60 fps)
  }
],
```
```json
"marks": [
  {
    "name": "line",
    "type": "line",
    "from": {"data": "table"},
    "interactive": false,
    "encode": {
      "enter": {
        "stroke": {"value": "rgb(15, 181, 174)"},
        "x": {"scale": "xTime", "field": "datetime0"}
      },
      "update": {
        "y": {"scale": "yLinear", "signal": "datum.value * (1 - pow(1 - timerValue, 3))"} // directly transform timerValue to create easing
      }
    }
  }
],
```

The `(1 - pow(1 - timerValue, 3))` is an implementation of [this easing function](https://easings.net/#easeOutCubic), which is a simpler approach than using a Vega scale.

This approach also supports inline ternary operators.  So, we can easily implement ease-in-out without needing to add multiple scales (the previous appraoch).  [We also get access to some more fun easing functions...](https://vega.github.io/editor/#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-nBOCJwbr-OJfSCS9xZKzH1apTYuxDj8sMuK540rbLKscpqxEurGWYlxKawKlJaSRVNbFbkrrUreuqFlQNmpQ2mkjdVWN9VnSo6zd8yshSCi3kxceQjkWoHeSCGehC6h8sODYknCImg3IxiWytUsgTaOk43xzlgb9lU-3AoA32YDlcvBAA)

Overall, this approach is simpler and more powerful than the previous approach.

### Drawbacks of Linear Timer with As-Needed Easing Multiplication
* In the Vega specs shown above, the linear timer starts at 0 when the spec loads.  So if the spec is ever modified, it will re-animate.  Any implementation of spec-based interactivity (like highlighting line points) must intentionally work around resetting the animation timer.

## 👻 Opacity animations
The developer explored two approaches for opacity animations:

### Linear Timer with Vega Scale scaling

weakness: scales aren't as smooth as as-needed easing multiplication

### Linear Timer with As-Needed Easing Multiplication

## 🎛️ Animations from y-axis

### TODO