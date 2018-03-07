VueJS testing
* https://vuejs.org/v2/guide/unit-testing.html
* https://blog.octo.com/en/tdd-with-vue-js/
* You will need to import VueJS 
  * That is the only thing that will understand your component
  * For testing the store, you don't need to import Vue because you will be testing Javascript code
* You will need to import the component under test 
```
<template>
  <v-btn
    :disabled="!isEnabled"
    @click="fireEvent"/>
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
  methods: {
    fireEvent () {
      this.$emit('buttonClick')
    }
  }
}
</script>
```
* Skeleton for each test case should look something similar to this 
```
import Vue from 'vue'
import sinon from 'sinon'
import TestComponent from '@/components/TestComponent'

describe('TestComponent.vue', function () {
  let vm // the main component object
  const Constructor = Vue.extend(TestComponent) // reassignment of the extend function
  // the props object to be passed to the component
  const props = {
    isEnabled: true
  }

  // execute before every testcase
  beforeEach('Reset the component to pristine state', function () {
    vm = new Constructor({ propsData: props }) // propsData is what to pass down for to the component
  })

  it('should have one button on the page', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    const buttons = vm // the component instance
      .$el // the HTML element where this component *lives*
      .querySelectorAll('button') // find all the `button` elements within this component's HTML element
    // this the is the assertion, check that the length of the array is one
    expect(buttons).to.have.lengthOf(1)
  })

  it('should have the button enabled', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    // this the is the assertion, check that the length of the array is one
    expect(vm.$data.isEnabled).to.equal(true)
  })

  it('should have a clickable button', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()
    // get the only button
    const button = vm.querySelector('button')
    // button should not be disabled
    expect(button.disabled).to.equal(false)
  })

  it('should fire a buttonClick event', function () {
    // mounting the component instance will make it render out the HTML elements
    vm.$mount()

    sinon.spy(vm, '$emit')

    // get the only button
    const button = vm.querySelector('button')

    // click the button to fire the event
    button.click()
    // the must be fired
    expect(vm.$emit).to.have.been.calledWith('buttonClick')
  })
})
```
