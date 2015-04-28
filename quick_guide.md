Here is a straight-forward guide to show you how to use the code.

## Build and Installation

You can just drag the source code into your project.

Or use cmake to build a dynamic or static library, just

```shell
$ cd <folder where you checkout the source>
$ mkdir build
$ cd build
$ cmake ../
$ make && sudo make install
```

## Declaring Events

An event object for invocation is used by sender object to perform notifications, usually it's a member variable of template class
CppEvent::Event<>.

For example, suppose you are developing a GUI project, you may need a
*clicked* event in a button class:

```c++
class Button: public Widget
{
public:
  Button(Widget* parent);

private:
  CppEvent::Event<> clicked_;
};
```

Use template arguments to declare an event which will send 1 or more parameters.

For example:

```c++
class ToggleButton: public Widget
{
public:
  ToggleButton(Widget* parent);

private:
  CppEvent::Event<bool> toggled_;
};
```

## Use EventRef<>

Add EventRef<> in putlic area:

```c++
class Button: public Widget
{
public:

  Button(Widget* parent);

  CppEvent::EventRef<> clicked ()
  {return clicked_};

private:
  CppEvent::Event<> clicked_;
};
```

## Connecting Events

Event consumer must be a subclass of CppEvent::Trackable.

```c++
class Consumer: public CppEvent
{
public:

  Consumer ();

  void OnDoSth ();
};
```

The following snippet shows connect a button's click event to a Consumer.

```c++
Button btn;
Consumer rec;

btn.clicked().connect(&rec, &rec::OnDoSth);
```

## Arguments

## Event Chaining

## Virtual Events
