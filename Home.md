Welcome to the myai_smartchat wiki!
 install via git or pip 

e.x python3

from myai_smartchat import WebSmartChatbot

bot = WebSmartChatbot()
bot.train("chat_data.json", epochs=200)
bot.save("websmart.pkl")

bot2 = WebSmartChatbot.load("websmart.pkl")

while True:
    q = input("You: ")
    if q.lower() in ["exit", "quit"]:
        break
    print("Bot:", bot2.predict(q))


it's unlimited, make simple ai projects for raspberry pi, your computer, maybe even lego ev3
