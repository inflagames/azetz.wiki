# Development Guia

For the development, we are using webpack.
The project can be started in dev mode just using the following command:

```
npm start
```

After this command is executed, you can open the game in the browser at this link [localhost:9000](http://localhost:9000). Because we are using the liveReload from webpack, every time you change something in the code, it will automatically refresh the game in the browser.

## Ship component

This is the component with the logic that will be used to show the ship in the scene.
Initially, a triangle will be used to represent the ship, until we decide to work on the design.

![ship](https://user-images.githubusercontent.com/10768089/130335961-bf31efd8-a9f5-4da6-b918-4a20df8f6844.png)

### Pivot of the ship

![pivot](https://user-images.githubusercontent.com/10768089/130336096-7b7969e6-7a62-4929-a48f-dd015f7eca0a.png)

### Ship coordinates

![Screenshot from 2021-08-22 00-22-36](https://user-images.githubusercontent.com/10768089/130336256-56403473-7231-4905-be05-e4bd09c49ba0.png)


### Class specification

**class**

```
class Ship {
  ...
};
```

**attributes**

- *rotation*: is in degrees, and represent the direction to where the ship should be rotated
- *x*: x coordinates of the ship
- *y*: y coordinates of the ship
- *width*: width side of the ship (see ship coordinates image)
- *height*: height side of the ship (see ship coordinates image)
- *backgroundColor*: ship color
