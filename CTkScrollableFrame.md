### Example Code:
Standard scrollable frame with vertical orientation:
```python
scrollable_frame = customtkinter.CTkScrollableFrame(master=root_tk, width=200, height=200)
```
Scrollable frame structured into a class:
```python
import customtkinter


class MyFrame(customtkinter.CTkScrollableFrame):
    def __init__(self, master, **kwargs):
        super().__init__(master, **kwargs)

        # add widgets onto the frame...
        self.label = customtkinter.CTkLabel(self)
        self.label.grid(row=0, column=0, padx=20)


class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()

        self.my_frame = MyFrame(master=self, width=300, height=200)
        self.my_frame.grid(row=0, column=0, padx=20, pady=20)


app = App()
app.mainloop()
```
which results in:

<img width="474" alt="Bildschirm­foto 2023-02-06 um 11 17 35" src="https://user-images.githubusercontent.com/66446067/216946002-cbff66ae-9fa8-4fbf-be91-bd3e58e32767.png">

The above example can be slightly modified, so that the scrollable frame completely fills the app window:
```python
class MyFrame(customtkinter.CTkScrollableFrame):
    def __init__(self, master, **kwargs):
        super().__init__(master, **kwargs)

        # add widgets onto the frame...
        self.label = customtkinter.CTkLabel(self)
        self.label.grid(row=0, column=0, padx=20)


class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()
        self.grid_rowconfigure(0, weight=1)
        self.grid_columnconfigure(0, weight=1)

        self.my_frame = MyFrame(master=self, width=300, height=200, corner_radius=0, fg_color="transparent")
        self.my_frame.grid(row=0, column=0, sticky="nsew")


app = App()
app.mainloop()
```
which results in:

<img width="428" alt="Bildschirm­foto 2023-02-06 um 12 32 52" src="https://user-images.githubusercontent.com/66446067/216960980-a6cb6daf-102b-448c-81a5-a0732f0a001b.png">

More examples can be found here:
https://github.com/TomSchimansky/CustomTkinter/blob/master/examples/scrollable_frame_example.py

### Arguments:

argument | value
--- | ---
master | root, Frame or Toplevel
width | width in px (inner frame dimensions)
height | height in px (inner frame dimensions)
corner_radius | corner radius in px
border_width | border width in px
fg_color | foreground color, tuple: (light_color, dark_color) or single color or "transparent"
border_color | border color, tuple: (light_color, dark_color) or single color
scrollbar_fg_color | scrollbar foreground color, tuple: (light_color, dark_color) or single color
scrollbar_button_color | scrollbar button color, tuple: (light_color, dark_color) or single color
scrollbar_button_hover_color | scrollbar button hover color, tuple: (light_color, dark_color) or single color
label_fg_color | label foreground color color, tuple: (light_color, dark_color) or single color
label_text_color | label text color, tuple: (light_color, dark_color) or single color
label_text | label text for label (title for frame)
label_font | font for label, tupel font or CTkFont
label_anchor | anchor for label, orientation of text, ("n", "ne", "e", "se", "s", "sw", "w", "nw", "center")
orientation | scrolling direction, "vertical" (default), "horizontal"

### Methods:

- #### .configure(attribute=value, ...)
    All attributes can be configured and updated.

- #### .cget(attribute_name)
    Pass attribute name as string and get current value of attribute. 
