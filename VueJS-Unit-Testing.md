VueJS testing
* https://vuejs.org/v2/guide/unit-testing.html
* https://blog.octo.com/en/tdd-with-vue-js/
* You will need to import VueJS 
  * That is the only thing that will understand your component
  * For testing the store, you don't need to import Vue because you will be testing Javascript code
* You will need to import the component under test 
* Skeleton for each test case should look something similar to this 
```
import Vue from 'vue'
import TestComponent from '@/components/shared/TestComponent'

describe('TestComponent.vue', function () {
  let vm // the main component object 
  const Constructor = Vue.extend() // reassignment of the extend function
  const props = { // the props object to be passed to the component 
    isEnabled: true
  }

  beforeEach("Reset the component to pristine state", function () { // execute before every testcase 
    vm = new Constructor({ propsData: props }) // propsData is what to pass down for to the component 
  })
  
  it('should have one button on the page', function () {
    vm.$mount() // mounting the component instance will make render out the HTML elements  

    const buttons = vm // the component instance 
                      .$el // the HTML element where this component *lives* 
                      .querySelectorAll('button') // find all the `button` elements within this component's HTML element
    // this the is the assertion, check that the length of the array is one
    expect(buttons).to.have.lengthOf(1)
  })

  it('should have the button enabled', function () {
    vm.$mount() // mounting the component instance will make render out the HTML elements  

    // this the is the assertion, check that the length of the array is one
    expect(vm.$data.isEnabled).to.be.true
  })
})
```
