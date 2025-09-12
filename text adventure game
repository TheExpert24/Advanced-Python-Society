import tkinter as tk
from tkinter import ttk, simpledialog, messagebox
import random

class LotRApp:
    def __init__(self, master):
        self.master = master
        master.geometry('800x600')  # Increased the window size
        master.configure(bg='#2E2E2E')

        # Character selection
        self.character_var = tk.StringVar()
        self.character_combo = ttk.Combobox(master, textvariable=self.character_var, font=('Arial', 12))
        self.character_combo['values'] = ('Frodo', 'Gandalf', 'Aragorn')
        self.character_combo.set('Frodo')
        self.character_combo.pack(pady=20)

        # Start button
        self.start_button = ttk.Button(master, text='Start Conversation', command=self.start_conversation, style='TButton')
        self.start_button.pack(pady=10)

        # Conversation text area with scrollbar
        self.conversation_frame = tk.Frame(master)
        self.conversation_frame.pack(pady=10)

        self.conversation_text = tk.Text(self.conversation_frame, height=20, width=80, wrap=tk.WORD, bg='#FFFFFF', fg='#000000', font=('Arial', 12))
        self.conversation_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

        self.scrollbar = tk.Scrollbar(self.conversation_frame, command=self.conversation_text.yview)
        self.scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
        self.conversation_text['yscrollcommand'] = self.scrollbar.set

        # Style for buttons
        style = ttk.Style()
        style.configure('TButton', font=('Arial', 12), padding=10, background='#4CAF50', foreground='white')
        style.map('TButton', background=[('active', '#45A049')])


        self.frodo_responses = [
            "I carry a heavy burden, but I must keep going.",
            "The Shire feels so far away; I hope to see peace return to Middle-Earth.",
            "Every step is a challenge, but Sam is my greatest ally.",
            "I fear for my friends, yet I will not give in.",
            "The Ring weighs heavily on my heart, but hope is all I have left.",
            "I wish I could go home, but I must see this through.",
            "The darkness is closing in, but I will not lose hope.",
            "I have seen the horrors of war, and it haunts me.",
            "Even the smallest person can change the course of the future.",
            "I must trust in my friends; they are my strength."
        ]

        self.gandalf_responses = [
            "A wizard is never late, for darkness is always lurking.",
            "The world is full of peril; you must choose wisely.",
            "Even the smallest person can change the course of the future.",
            "The journey ahead will be fraught with danger, but trust in your strength.",
            "Remember, the shadows are not to be feared; the light will guide you.",
            "There is much to discuss, my friend; wisdom comes with patience.",
            "The fate of Middle-Earth hangs in the balance; we must act.",
            "Courage is found in unlikely places; do not underestimate yourself.",
            "The road goes ever on; we must walk it together.",
            "Hope is a powerful weapon; wield it wisely."
        ]

        self.aragorn_responses = [
            "I am Aragorn, son of Arathorn; the time of kings has returned.",
            "We must unite against the darkness; every man must choose his side.",
            "Hope is a powerful weapon, and together we shall prevail.",
            "The fate of Middle-Earth hangs in the balance; we must act with courage.",
            "In the face of despair, we find our strength; let us not falter.",
            "The blood of Numenor flows in my veins; I will not back down.",
            "Every man must choose his path; I choose to fight for what is right.",
            "The shadows may be deep, but the light of hope shines brighter.",
            "We are not alone; the strength of our allies will guide us.",
            "Let us stand together, for united we are stronger than any foe."
        ]
    def start_conversation(self):
        character = self.character_var.get()
        minutes = simpledialog.askinteger("Input", f"How many minutes do you want to speak with {character}?", 
                                          parent=self.master, minvalue=1, maxvalue=60)
        
        if minutes:
            self.conversation_text.delete('1.0', tk.END)
            self.conversation_text.insert(tk.END, f"{character}: Hello, have you come to speak with me?\n\n")
            
            for _ in range(minutes):
                user_input = simpledialog.askstring("Your Response", "What do you want to say next?", parent=self.master)
                if user_input:
                    self.conversation_text.insert(tk.END, f"{character}: {user_input}\n")
                    self.conversation_text.insert(tk.END, f"{self.get_character_response(character)}\n\n")
                else:
                    break

            self.conversation_text.insert(tk.END, f"\nThe conversation has lasted for {minutes} minutes.")
            self.conversation_text.see(tk.END)  # Scroll to the end

    def get_character_response(self, character):
        if character == 'Frodo':
            return random.choice(self.frodo_responses)
        elif character == 'Gandalf':
            return random.choice(self.gandalf_responses)
        elif character == 'Aragorn':
            return random.choice(self.aragorn_responses)

if __name__ == '__main__':
    root = tk.Tk()
    app = LotRApp(root)
    root.mainloop()
