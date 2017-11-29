* emitter.addListener('eventname','listener function')

* emitter.on('eventname','listener function')

이 메서드들은 eventname에 해당하는 이벤트에 대해서 'listener function' 이름의 함수가 매번 호출 되도록 한다.
이벤트에 함수를 binding 할때는 하나의 이벤트에 여러개의 listener를 바인딩 할 수 있으며, 최대 바인딩 개수는 디폴트 값은 10개이다.

* emitter.once('eventname','listener function')

이 메서드들은 eventname에 해당하는 이벤트에 대해서 'listener function' 이름의 함수가 처음 한번만 호출 되도록 한다.

* emitter.removeListener('eventname','listener function')

이 메서드는 "eventname"에 바인딩 되어 있는 "listener function" 이름의 함수와의 binding을 제거한다.

* emitter.removeAllListener(['eventnames'])

인자는 배열형으로, 배열내에 들어가 있는 "eventnames"에 각각 바인딩 된 모든 함수에 대한 바인딩을 제거한다.

* emitter.setMaxListeners(n)

해당 eventEmitter에 바인딩될 수 있는 이벤트의 수를 조정한다.

* emitter.listeners(event)

"event"이름의 이벤트에 바인딩된 모든 callback 함수 이름을 리턴한다.

* emitter.emit('eventname',[args])

"eventname"의 이벤트를 생성하고, 이벤트를 생성할 당시 [args]에 정의된 값 들을 이벤트와 함께 전달한다.



출처: [http://bcho.tistory.com/885?category=513811](http://bcho.tistory.com/885?category=513811)[조대협의 블로그]