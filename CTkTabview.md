## Widget will be available with version 5.0.0!

<img width="708" alt="Bildschirmfoto 2022-10-13 um 23 14 27" src="https://user-images.githubusercontent.com/66446067/195711943-1533bcc0-3203-4ed2-8dd1-dc653ae897f7.png">

#### Example Code:
Recommended usage:
```python
tabview = customtkinter.CTkTabview(app)
tabview.pack(padx=20, pady=20)

tabview.add("tab 1")  # add tab at the end
tabview.add("tab 2")  # add tab at the end
tabview.set("tab 2")  # set currently visible tab

button_1 = customtkinter.Button(tabview.tab("tab 1"))
button.pack(padx=20, pady=20)
```

It's also possible to save tabs in extra variables:
```python
tabview = customtkinter.CTkTabview(app)
tabview.pack(padx=20, pady=20)

tab_1 = tabview.add("tab 1")
tab_2 = tabview.add("tab 2")
tabview.set("tab 2")

button_1 = customtkinter.Button(tab_1)
button.pack(padx=20, pady=20)
```
The tabs are instances of CTkFrame, so any widgets can be placed on them.


#### Arguments:

argument | value
--- | ---
master | root, frame, top-level
width | width in px, tabs will be slightly smaller
height | height in px, tabs will be slightly smaller
corner_radius | corner radius in px
border_width | border width in px
fg_color | foreground color of the tabview itself and the tabs, tuple: (light_color, dark_color) or single color
border_color | border color, tuple: (light_color, dark_color) or single color
segmented_button_fg_color | foreground color of segmented button, tuple: (light_color, dark_color) or single color
segmented_button_selected_color | selected color of segmented button, tuple: (light_color, dark_color) or single color
segmented_button_selected_hover_color | selected hover color of segmented button, tuple: (light_color, dark_color) or single color
segmented_button_unselected_color | unselected color of segmented button, tuple: (light_color, dark_color) or single color
segmented_button_unselected_hover_color | unselected hover color of segmented button, tuple: (light_color, dark_color) or single color
text_color | text color of segmented button, tuple: (light_color, dark_color) or single color
text_color_disabled | text color of segmented buttons when widget is disabled, tuple: (light_color, dark_color) or single color
command | function will be called when segmented button is clicked
state | "normal" or "disabled"


### Methods:

- #### .configure(attribute=value, ...)
    All attributes can be configured and updated.

- #### .cget(attribute_name)
    Get values of all attributes specified as string.

- #### .tab(name)
    Returns reference to tab with given name.
    ```python
    button = customtkinter.CTkButton(master=tabview.tab("tab name"))
    ```

- #### .insert(index, name)
    Insert tab with name at position of index, name must be unique.

- #### .add(name)
    Add tab with name at the end, name must be unique.

- #### .delete(name)
    Delete tab with name.

- #### .set(name)
    Set tab with name to be visible.

- #### .get()
    Get name of tab that's currently visible.
