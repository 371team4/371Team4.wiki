VueJS testing
* https://vuejs.org/v2/guide/unit-testing.html
* https://blog.octo.com/en/tdd-with-vue-js/
* You will need to import VueJS 
  * That is the only thing that will understand your component
  * For testing the store, you don't need to import Vue because you will be testing Javascript code
* Testing Data can be done by calling `vm.$data` not vm.<some_property>
* Testing Computed props needs to be done in a `Vue.nextTick(() => {  })`
* You will need to import the component under test 
* **Use Mocks and props to test the components, DO NOT rely on the props in the component itself**
* Skeleton for each test case should look something similar to this 
```
import Vue from 'vue'
import sinon from 'sinon'
import TestComponent from '@/components/TestComponent'

describe.only('TestComponent.vue', function () {
  let vm // the main component object
  const Constructor = Vue.extend(TestComponent) // reassignment of the extend function
  // the props object to be passed to the component
  const props = {
    isEnabled: true
  }

  // execute before every testcase
  beforeEach('Reset the component to pristine state', function () {
    // propsData is what to pass down for to the component
    vm = new Constructor({ propsData: props })
  })

  it('should have data with name message', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    expect(vm.$data).to.have.property('message', 'Hello')
  })
})
```
* Example of a complete test case
```
<template>
  <v-container>
    <v-btn
      :disabled="!isEnabled"
      @click="fireEvent"
      :label="label"/>
  </v-container>
</template>

<script>
export default {
  name: 'TestComponent',
  props: {
    isEnabled: {
      type: Boolean,
      default: true
    }
  },
  data () {
    return {
      message: 'Hello'
    }
  },
  computed: {
    label () {
      return this.message.concat(' World')
    }
  },
  methods: {
    fireEvent () {
      this.$emit('buttonClick')
    }
  }
}
</script>
```
```
import Vue from 'vue'
import sinon from 'sinon'
import TestComponent from '@/components/TestComponent'

describe.only('TestComponent.vue', function () {
  let vm // the main component object
  const Constructor = Vue.extend(TestComponent) // reassignment of the extend function
  // the props object to be passed to the component
  const props = {
    isEnabled: true
  }

  // execute before every testcase
  beforeEach('Reset the component to pristine state', function () {
    // propsData is what to pass down for to the component
    vm = new Constructor({ propsData: props })
  })

  it('should have data with name message', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    expect(vm.$data).to.have.property('message', 'Hello')
  })

  it('should update the label of the button', function (done) {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()
    // get the only button
    const button = vm.$el.querySelector('button')
    // check that the label on the button is Hello world
    expect(button.getAttribute('label')).to.equal('Hello World')

    // change the value of message
    vm.$data.message = 'Bye'

    // check that data was set correctly
    expect(vm.$data).to.have.property('message', 'Bye')

    // the computed property will get triggered on the nex tick
    Vue.nextTick(() => {
      expect(button.getAttribute('label')).to.equal('Bye World')
      // must call done() to tell mocha we are done testing this aysnc statement
      done()
    })
  })

  it('should have one button on the page', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    const buttons = vm // the component instance
      .$el // the HTML element where this component *lives*
      .querySelectorAll('button') // find all `button` elements within component's HTML
    // this the is the assertion, check that the length of the array is one
    expect(buttons).to.have.lengthOf(1)
  })

  it('should have a clickable button', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()
    // get the only button
    const button = vm.$el.querySelector('button')
    // button should not be disabled
    expect(button.disabled).to.equal(false)
  })

  it('should fire a buttonClick event', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    sinon.spy(vm, '$emit')

    // get the only button
    const button = vm.$el.querySelector('button')

    // click the button to fire the event
    button.click()
    // the must be fired
    expect(vm.$emit).to.have.been.calledWith('buttonClick')
  })
})
```
