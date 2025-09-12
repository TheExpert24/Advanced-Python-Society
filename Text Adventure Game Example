import tkinter as tk
from tkinter import ttk, simpledialog
import random

class MedeaApp:
    def __init__(self, master):
        self.master = master
        master.title('Speak with Medea')
        master.geometry('500x500')  # Increase the window size

        self.character_var = tk.StringVar()
        self.character_combo = ttk.Combobox(master, textvariable=self.character_var)
        self.character_combo['values'] = ('Jason', 'Creon', 'Choir')
        self.character_combo.set('Jason')
        self.character_combo.pack(pady=10)

        self.start_button = ttk.Button(master, text='Start Conversation', command=self.start_conversation)
        self.start_button.pack(pady=10)

        # Increased height and width for the conversation text area
        self.conversation_text = tk.Text(master, height=20, width=60)  # Adjusted size
        self.conversation_text.pack(pady=10)

    def start_conversation(self):
        character = self.character_var.get()
        minutes = simpledialog.askinteger("Input", f"How many minutes do you want to speak with Medea as {character}?", 
                                          parent=self.master, minvalue=1, maxvalue=60)
        
        if minutes:
            self.conversation_text.delete('1.0', tk.END)
            self.conversation_text.insert(tk.END, f"Medea: Hello, {character}. Have you come to speak with me?\n\n")
            
            for _ in range(minutes):
                user_input = simpledialog.askstring("Your Response", "What do you want to say next?", parent=self.master)
                if user_input:
                    self.conversation_text.insert(tk.END, f"{character}: {user_input}\n")
                    self.conversation_text.insert(tk.END, f"{self.get_medea_response(character)}\n\n")
                else:
                    break

            self.conversation_text.insert(tk.END, f"\nMedea has been speaking for {minutes} minutes.")

    def get_medea_response(self, character):
        if character == 'Jason':
            return self.medea_speaks()
        elif character == 'Creon':
            return self.medea_speaks_again()
        elif character == 'Choir':
            return self.medea_speaks_to_choir()

    def medea_speaks(self):
        openings = [
            "Jason, my love,",
            "Oh, treacherous Jason,",
            "Hear me, son of Aeson,",
            "You who sailed on the Argo,",
            "My once-beloved husband,",
        ]

        contents = [
            "do you remember the trials we faced together?",
            "your betrayal burns hotter than the fires of Colchis.",
            "the children you've forsaken cry out for justice.",
            "my magic grows stronger with each passing day.",
            "Corinth will never forget the wrath of Medea.",
        ]

        closings = [
            "Remember who I am.",
            "You will rue this day.",
            "Our story is far from over.",
            "Vengeance will be mine.",
            "May the Furies haunt your dreams.",
        ]

        return f"Medea: {random.choice(openings)} {random.choice(contents)} {random.choice(closings)}"

    def medea_speaks_again(self):
        openings = [
            "Creon, ruler of Corinth,",
            "Oh, suspicious Creon,",
            "Hear me, King of this land,",
            "You who wield power here,",
            "Creon, father of the bride,"
        ]

        contents = [
            "do you truly believe I pose a threat to your kingdom?",
            "your fear of me is misplaced, yet understandable.",
            "the children you would exile are innocent in this.",
            "my reputation precedes me, but do not judge too hastily.",
            "Corinth will remember how you treat a desperate mother."
        ]

        closings = [
            "Consider well your next move.",
            "Grant me but one day more.",
            "Your decision will echo through history.",
            "Show wisdom in your judgment.",
            "May the gods guide your choice."
        ]

        return f"Medea: {random.choice(openings)} {random.choice(contents)} {random.choice(closings)}"

    def medea_speaks_to_choir(self):
        openings = [
            "Oh citizens of Corinth,",
            "Women of this land,",
            "Hear me, daughters of Greece,",
            "You who witness my plight,",
            "Fellow mothers and wives,"
        ]

        contents = [
            "do you not see the injustice that befalls me?",
            "your silence in the face of my exile is deafening.",
            "the children they would banish are innocent in this.",
            "my reputation may precede me, but do not judge too hastily.",
            "Corinth will remember how it treated a desperate mother."
        ]

        closings = [
            "Consider well your response.",
            "Grant me but your voices.",
            "Your silence or support will echo through history.",
            "Show wisdom in your judgment.",
            "May the gods guide your hearts."
        ]

        return f"Medea: {random.choice(openings)} {random.choice(contents)} {random.choice(closings)}"

if __name__ == '__main__':
    root = tk.Tk()
    app = MedeaApp(root)
    root.mainloop()
