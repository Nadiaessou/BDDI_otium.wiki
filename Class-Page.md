`class Page{`
    `constructor(desktop, mobile) {`
        `this.mobile = {`
            `element: document.createElement("section"),`

            `listeners: mobile.listeners,`
            `socketOn: mobile.socketOn,`

            `transitionOut: mobile.transitions[0],`
            `transitionIn: mobile.transitions[1]`
            
        `}`

        `this.desktop = {`
            `element: document.createElement("section"),`

            `listeners: desktop.listeners,`
            `socketOn: desktop.socketOn,`

            `transitionOut: desktop.transitions[0],`
            `transitionIn: desktop.transitions[1]`
        `}`
        
        `this.desktop.element.classList.add(this.desktop.transitionOut)`
        `this.mobile.element.classList.add(this.mobile.transitionOut)`

        `this.mobile.element.innerHTML = mobile.html`
        `this.desktop.element.innerHTML = desktop.html`
    `}`

    `addListeners(device){`
        `this[device].listeners.forEach(listeners => {`
            `document.querySelectorAll(listeners[0]).forEach(el => {`
                `el.addEventListener(listeners[1] , listeners[2])`
            `})`
        `})`
    `}`

    `removeListener(device){`
        `this[device].listeners.forEach(listeners => {`
            `document.querySelectorAll(listeners[0]).forEach(el => {`
                `el.removeEventListener(listeners[1] , listeners[2])`
            `})`
        `})`
    `}   `
`}`