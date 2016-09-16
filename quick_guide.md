Quick Guide
===========

## Build and Installation

You can just drag the source code into your C++ project.

Or use cmake to build a dynamic or static library, just

```shell
$ cd <folder where you checkout the source>
$ mkdir build
$ cd build
$ cmake ../
$ make && sudo make install
```

By default, it will install header files to `/usr/local/include/cppevent`, and
library binary to `/usr/local/lib`.

Available cmake options:

- `CMAKE_INSTALL_PREFIX`: this is a built-in cmake option, which you can use to specify where to install the headers and library. Default is `/usr/local`.
- `BUILD_UNIT_TEST`: A boolean option to compile the unit test code. Default is `OFF`.
- `WITH_QT5`: A boolean option to compile test code to compare this project with Qt5 signal-slot. Default: `OFF`.

An example to use all these options:

```shell
$ cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_UNIT_TEST=ON -DWITH_QT5=ON
```

**Note:** To compile test code to compare with boost::signals, you need to install boost signals dev package. To compile test code to compare with Qt signal slot, you need to install Qt5 package.


## Declare Event

Use the template class `cppevent::Event<>` to declare an event. In most cases, you need to use it as a member variable in your class, you can put it in any area of `public`, `protected`, `private` as you want. But the recommended way to expose the event to public is return a `cppevent::EventRef<>` in a public member function, which give a reference to event object.

For example, suppose you are developing a GUI project, you may need a
`clicked` event in a button class:

**Example 1.** Button class with 'clicked' event

```c++
class Button: public Widget
{
public:

    // ...

    // Event connection interface
    inline cppevent::EventRef<> clicked ()
    {return clicked_;}

private:

    // Event implementation
    cppevent::Event<> clicked_;
};
```

**Note:** an event object is not copyable. e.g.

```c++
cppevent::Event<> event1;
cppevent::Event<> event2(event1);	// Error
cppevent::Event<> event3;
event3 = event1;	// Error
```

## Arguments

Events can have arbitrary number of arguments (based on variadic templates support in C++11). Types of arguments are specified as arguments for template class `cppevent::Event<>`.

For example:

```c++
using namespace cppevent;

Event<bool> event1;
Event<const String&, size_t> event2;
```

## Trackable object

An event can only be connected to an object (event handler) which inherits from `cppevent::Trackable` or its subclass.

Here's a simple example to define a `Widget` class:

```c++
class Widget: public cppevent::Trackable
{
  // ...
  
  // A public method to receive event from cppevent::Event<int, int>
  void onValidUpdate (const cppevent::Sender* sender, int arg1, int arg2);
  
  // A regular method
  void onInvalidUpdate (int arg1, int arg2);
};
```
**Note:** In `libcppevent`, events can only be connected to special methods whose first argument MUST be `const cppevent::Sender*`. The first argument works like a signature to mark this kind of method is an event handler, and it can provide important information in runtime for fast process. So in the example above, only the `onValidUpdate` can be connected.

(If you do want to call any method, consider using `cppevent::Delegate`.)

## Connect Event

Events can be connected to event handlers. In `libcppevent`, event
handlers are member functions bound to the specific object. Internally libcppevent implement delegate in a way inspired by
[Fast C++ Delegate: Boost.Function 'drop-in' replacement and multicast](http://www.codeproject.com/Articles/18389/Fast-C-Delegate-Boost-Function-drop-in-replacement) by JaeWook Choi.

**Note:** You cannot connect event to *any* member function. You
can only connect an event to member functions of a `cppevent::Trackable`
or subclass. This design makes sure when the `cppevent::Trackable` object is
deleted, all event connection will be removed safely.

<div  align="center">
<img src="https://github.com/zhanggyb/libcppevent/blob/master/doc/graphics/example.png" width = "400" alt="Example" align=center />
</div>

Connection is established by the `connect()` method of the
`cppevent::EventRef<>`. The method requires 3 arguments.

- A pointer to a `cppevent::Trackable` object.
- A pointer to the member function of the receiver object.
- The position where to insert the connection. Default is `-1`, which means append this new connection.

**Example 2.** Connect a button to a label widget.

```c++

class Widget: public cppevent::Trackable;

class Label: public Widget
{
public:

    Dialog (Widget* parent);

    void OnUpdate (const cppevent::Sender* sender);
};

Button* btn = new Button;
Label* lbl = new Label;

btn->clicked().connect(lbl, &Label::OnUpdate);
```

### Multiple Connections

**Note:** If you call the `connect()` multiple times, it will create the same number of connections.

```c++
btn->clicked().connect(lbl, &Label::OnUpdate);  // 1
btn->clicked().connect(lbl, &Label::OnUpdate);  // 2
btn->clicked().connect(lbl, &Label::OnUpdate);  // 3
// now the btn's clicked event has 3 connections
```

This is because the `connect()` does not check if the delegate already exists, to
provide the [multicast](#multicast).

### Insert Position

`cppevent::Event<>` holds a list to store connections, the third argument of `connect()` assigns where to insert the new connection:

- if >= 0, insert in order, so `0` will always push front the new connection.
- if < 0, insert in reverse order, so `-1` (the default) will always push back the new connection.
- You can assign any number (in `int`) of the position, so a large positive number is the same as push back, a very negative is the same as push front.

## Fire Event

After an event is connected to a member function, you can fire the event at the appropriate time in your application, with the same variadic arguments you decalre the event.

**Example 3.** Fire the button's `clicked` event.

```c++
class Button: public Widget
{
public:

    // ...

    // Event connection interface
    inline cppevent::EventRef<> clicked ()
    {return clicked_;}

protected:

  virtual void mouseDown (Input* input) override
  {
    // do sth...
    clicked_.Fire();  // now fire the event
  }

private:

    // Event implementation
    cppevent::Event<> clicked_;
};
```

## Disconnect Event

There're 2 methods for disconnecting from member function:

- `disconnect_all (T* obj, void (T::*method) (const cppevent::Sender*, ParamTypes...))`
- `disconnect_once (T* obj, void (T::*method) (const cppevent::Sender*, ParamTypes...), int start_pos = -1)`

The first one will remove all connections match the delegate to the member function.
The second one will start to search the connection list forward or backward from the `start_pos`, and remove *only* the first one found.

For example:

```c++
btn->clicked().connect(lbl, &Label::OnUpdate);  // 1
btn->clicked().connect(lbl, &Label::OnUpdate);  // 2
btn->clicked().connect(lbl, &Label::OnUpdate);  // 3

btn->clicked().disconnect_once(lbl, &Label::OnUpdate); // This will remove the #3 connection.
btn->clicked().disconnect_all(lbl, &Label::OnUpdate);  // This will remove the remaining #1,#2 connections.
```

## Connection control in Trackable

You can disconnect the event when being invoked in an trackable object, but use `Unbind...(const Sender* sender, ...)`.

For example, you may want to delete self when received an event:

```c++
void Label::OnUpdate (const cppevent::Sender* sender)
{
	UnbindOnce(sender);
	
	delete this;
}
```

## Multicast

**Note:** `cppevent::Event<>` supports multicast, when you fire an event, it will invoke all connected methods.

<div  align="center">
<img src="https://github.com/zhanggyb/libcppevent/blob/master/doc/graphics/multicast.png" width = "400" alt="Example" align=center />
</div>

```c++
Button* btn = new Button;
Label* lbl1 = new Label;
Label* lbl2 = new Label;
Label* lbl3 = new Label;

btn->clicked().connect(lbl1, &Label::OnUpdate);
btn->clicked().connect(lbl2, &Label::OnUpdate);
btn->clicked().connect(lbl3, &Label::OnUpdate);
```
Now when fire the `clicked` event, all three `OnUpdate()` member functions in different objects will be invoked in order.

## Event Chaining

A `cppevent::EventRef<>` object can be used as an event handler too, as the `cppevent::Event<>` is also a trackable object.

<div  align="center">
<img src="https://github.com/zhanggyb/libcppevent/blob/master/doc/graphics/eventchaining.png" width = "560" alt="Example" align=center />
</div>

**Example 4.** Event chaining

```c++

Button* btn1 = new Button;
Button* btn2 = new Button;

btn1->clicked().connect(btn2->clicked());

```

Click btn1 will fire `clicked()` event in btn2.

You can disconnect the connection to another event by:

- `disconnect_all()`
- `disconnect_once()`

Same as the member function situation [above](#disconnect_event).

For example:

```c++
btn1->clicked().disconnect_once(btn2->clicked());
btn1->clicked().disconnect_all(btn2->clicked());
```

**Note:** You can remove all connections to member functions and events with `disconnect_all()`.

## Virtual Member Function

Member function which is connected to an event can be virtual and abstract (pure
  virtual).

**Example 5.** Connect event to a virtual method

```c++
class Widget: public cppevent::Observer;

class AbstractDialog: public Widget
{
public:
  AbstractDialog (Widget* parent);

  virtual void OnUpdate (const cppevent::Sender* sender) = 0; // pure virtual

};

class Dialog: public AbstractDialog
{
public:
    Dialog (Widget* parent);
    virtual void OnUpdate (const cppevent::Sender* sender) = override;
};

AbstractDialog *dlg = new Dialog();
btn1->clicked().connect(dlg, &AbstractDialog::OnUpdate);
```

## Complex Example

<div  align="center">
<img src="https://github.com/zhanggyb/libcppevent/blob/master/doc/graphics/complex.png" width = "400" alt="Example" align=center />
</div>

## Performance

Faster than boost::signal2 and Qt signal-slot.

## Advice On Multi-thread Programming

**Warning:** libcppevent does not provide any protection in multi-thread environment. You should take care of the racecondition in your code.

*TBD*

## Use Delegate Only

A delegate is an object that represents references to methods with a particular
parameter list and return type. You can instantiate a delegate with variadic
template:

```c++
cppevent::Delegate<typename ReturnType, typename ... ParamTypes>
```

For example:

```c++
class Consumer
{
public:
  // ...

  float foo (int arg1, int arg2);
  float constfoo (int arg1, int arg2) const;
};

Consumer obj;

cppevent::Delegate<float, int, int> delegate = cppevent::Delegate<float, int, int>::from_method(&obj, &Consumer::foo);
```

You can invoke (or call) the method through the delegate instance:

```c++
float ret = delegate(1, 2);
```

### Construct

A delegate object can be constructed in different ways:

```c++
using namespace cppevent;
Delegate<float, int, int> d0; // Empty delegate
Delegate<float, int, int> d1(&obj, &Consumer::foo); // Construct a delegate points to a method
Delegate<float, int, int> d2(&obj, &Consumer::constfoot); // Construct a delegate points to a const method
Delegate<float, int, int> d3 = Delegate<float, int, int>::from_method(&obj, &Consumer::foo);  // Construct with static method
Delegate<float, int, int> d4 = Delegate<float, int, int>::from_method(&obj, &Consumer::constfoo);  // Construct with static method
Delegate<float, int, int> d5 = d4;
Delegate<float, int, int> d6(d5);
```

### Invoke

Invoke the delegate with arguments:

```c++
float ret = d1(1, 2);
```

### Boolean

The Delegate class override the `bool` operator, returns true if it's assigned a method.

```c++
if(d0) {} // false
if(d1) {} // true
```

You can compare 2 delegates:

```c++
if(d0 == d1) {} // false
if(d4 == d5) {} // true
if(d3 != d4) {} // true
if(d3 < d4) {} // no meaning, but necessary if you store a delegate in a unordered containers, e.g. std::set
if(d3 > d4) {} // ditto
```

Or check if it points to the method:

```c++
if(d1.equal(&obj, &Consumer::foo)) {} // true
```
