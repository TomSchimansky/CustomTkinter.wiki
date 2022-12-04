### Example Code:
```python
frame = customtkinter.CTkFrame(master=root_tk,
                               width=200,
                               height=200,
                               corner_radius=10)
frame.pack(padx=20, pady=20, sticky="nsew")
```

### Arguments:

argument | value
--- | ---
master | root, Frame or Toplevel
width | slider width in px
height | slider height in px
border_width | width of border in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
border_color | border color, tuple: (light_color, dark_color) or single color

### Methods:

- #### .configure(attribute=value, ...)
    All attributes can be configured and updated.

- #### .cget(attribute_name)
    Pass attribute name as string and get current value of attribute. 

- #### .bind(sequence=None, command=None, add=None)
