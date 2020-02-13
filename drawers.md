### install** @material-ui/icons**

* import   SwipeableDrawer from material core
* import MenuIcon from "@material-ui/icons/Menu";

const iOS = process.browser && /iPad|iPhone|iPod/.test(navigator.userAgent);

This check if we are on ios device
IconButton is for applying button styles to icons or any component


```js

  const drawer = (
    <React.Fragment>
      <SwipeableDrawer
        disableBackdropTransition={!iOS}
        disableDiscovery={iOS}
        open={openDrawer}
        onClose={() => setOpenDrawer(false)}
        onOpen={() => setOpenDrawer(true)}>
       
      </SwipeableDrawer>

      <IconButton>
        <MenuIcon onClick={() => setOpenDrawer(!openDrawer)} disableRipple />
      </IconButton>
    </React.Fragment>
  );

```