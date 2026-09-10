Code example to click function:  


names=[]
buttons=[]
def click(name,button):
    names.append(name)
    buttons.append(button)
    button.config(state="disabled")
    if len(buttons)==2: 
        if names[0]!=names[1]:
            buttons[0].config(state="normal")
            buttons[1].config(state="normal")
        names.clear() 
        buttons.clear() 