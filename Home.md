Welcome to the XP-bot-01-05-25 wiki!

import logging
import nest_asyncio
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes, ConversationHandler, CallbackQueryHandler

# Apply nest_asyncio to patch the event loop
nest_asyncio.apply()

# --- Configuration (Environment Variables) ---
BOT_TOKEN = "7746199217:AAEgPT7ysdo4dj95agfS87McdQKow1q3e2M"
ADMIN_WHATSAPP_NUMBER = 89801250101
ADMIN_ID = 6933811306

if not BOT_TOKEN:
    print("Error: Missing BOT_TOKEN environment variable.")
    exit(1)

if not ADMIN_WHATSAPP_NUMBER:
    print("Error: Missing ADMIN_WHATSAPP_NUMBER environment variable.")
    exit(1)

# --- Logging ---
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(name)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

# --- Global Variables ---
NGN_RUB_X = None  # Initialize to None
NGN_RUB_Y = None  # Initialize to None
RUB_NGN_X = None  # Initialize to None
RUB_NGN_Y = None  # Initialize to None

# --- Exchange Rate Functions ---

def NGN_RUB(z=None):
    """
    Calculate the exchange rate from NGN to RUB and convert an amount.
    """
    global NGN_RUB_X, NGN_RUB_Y

    if NGN_RUB_X is None or NGN_RUB_Y is None:
        return "Exchange rate for NGN to RUB is not set. Awaiting admin permission to display rate."

    # Calculate exchange rate
    exchange_rate = round((NGN_RUB_X / NGN_RUB_Y) * 1.025, 2)

    if z is not None:
        # Calculate converted amount
        converted_amount = z / exchange_rate
        return f"Currently NGN/RUB is {exchange_rate}\nThe current amount in Ruble is {round(converted_amount, 2)}\nCheck the admin account details on the description or click /start to begin a new conversation"
    else:
        return f"Currently NGN/RUB is {exchange_rate}"

def RUB_NGN(z=None):
    """Calculate RUB to NGN exchange rate and conversion."""
    global RUB_NGN_X, RUB_NGN_Y

    if RUB_NGN_X is None or RUB_NGN_Y is None:
        return "Exchange rate for RUB to NGN is not set. Awaiting admin permission to display rate."

    # Calculate exchange rate
    exchange_rate = round((RUB_NGN_X / RUB_NGN_Y) * 0.95, 2)

    if z is not None:
        converted_amount = z * exchange_rate
        return f"Currently RUB/NGN is {exchange_rate}\nThe current amount in Naira is {round(converted_amount, 2)}\nCheck the admin account details on the description or click /start to begin a new conversation"
    else:
        return f"Currently RUB/NGN is {exchange_rate}"

# --- Conversation States ---
(CURRENCY_SELECTION, AMOUNT_INPUT, CONFIRM_TRANSFER, ACCOUNT_NUMBER_INPUT) = range(4)

# --- Telegram Bot Handlers ---

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    logger.info("User started the bot.")
    keyboard = [
        [InlineKeyboardButton("1. NGN to RUB", callback_data='1')],
        [InlineKeyboardButton("2. RUB to NGN", callback_data='2')],
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text("Welcome to XchangePlus Bot! Fast exchanges, Secure gains. What would you like to do?", reply_markup=reply_markup)
    return CURRENCY_SELECTION

async def currency_selection(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    option = query.data  # Get the selected option from the callback data

    if option == '1':
        response = NGN_RUB()
        await query.edit_message_text(response)
        if "not set" not in response:  # Only proceed if the rate is set
            await query.message.reply_text("Enter the amount of NGN you want to convert or click /start to begin a new conversion:")
            context.user_data['currency_action'] = "NGN_RUB"
            return AMOUNT_INPUT
    elif option == '2':
        response = RUB_NGN()
        await query.edit_message_text(response)
        if "not set" not in response:  # Only proceed if the rate is set
            await query.message.reply_text("Enter the amount of RUB you want to convert or click /start to begin a new conversion:")
            context.user_data['currency_action'] = "RUB_NGN"
            return AMOUNT_INPUT

async def amount_input(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        amount = float(update.message.text)
        context.user_data['amount'] = amount
        logger.info(f"User entered amount: {amount}")
        if context.user_data['currency_action'] == "NGN_RUB":
            await update.message.reply_text(NGN_RUB(amount))
        elif context.user_data['currency_action'] == "RUB_NGN":
            await update.message.reply_text(RUB_NGN(amount))

        keyboard = [
            [InlineKeyboardButton("Yes", callback_data='yes')],
            [InlineKeyboardButton("No", callback_data='no')],
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        await update.message.reply_text("Confirm transfer?", reply_markup=reply_markup)
        return CONFIRM_TRANSFER
    except ValueError:
        await update.message.reply_text("Invalid amount. Please enter a number or click /start to begin new conversion.")
        return AMOUNT_INPUT

async def confirm_transfer(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    user_response = query.data  # 'yes' or 'no'

    if user_response == 'yes':
        await query.edit_message_text("Please provide your account details for confirmation. click /start to begin a new conversation.")
        return ACCOUNT_NUMBER_INPUT
    elif user_response == 'no':
        await query.edit_message_text("Transfer cancelled. click /start to begin a new conversion.")
        return ConversationHandler.END

async def account_number_input(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_account_number = update.message.text
    context.user_data['user_account_number'] = user_account_number
    logger.info(f"User provided account number: {user_account_number}")

    admin_whatsapp_number = ADMIN_WHATSAPP_NUMBER  # Get from env variable

    if not admin_whatsapp_number:
        logger.error("Missing ADMIN_WHATSAPP_NUMBER environment variable.")
        await update.message.reply_text("An error occurred. Please try again later.")
        return ConversationHandler.END

    await update.message.reply_text(
        "Thank you! Your transaction is being processed. You will be credited within 5-10 minutes. click /start to begin new conversion. "
        "Drop transaction receipt and account to credit for XchangePlus on WhatsApp: <a href='https://wa.me/+79801250101'>Chat with XchangePlus</a> "
        "or Telegram: <a href='https://t.me/Malik_Babatunde'>@Malik_Babatunde</a>",
        parse_mode='HTML'
    )
    return ConversationHandler.END

# --- Admin Commands ---

async def set_ngn_rub(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.from_user.id != ADMIN_ID:
        await update.message.reply_text("Unauthorized access!")
        return

    global NGN_RUB_X, NGN_RUB_Y
    try:
        NGN_RUB_X = float(context.args[0])
        NGN_RUB_Y = float(context.args[1])
        await update.message.reply_text(f"NGN_RUB_X set to {NGN_RUB_X}, NGN_RUB_Y set to {NGN_RUB_Y}.")
    except (ValueError, IndexError):
        await update.message.reply_text("Usage: /setngnrub <X> <Y>")

async def set_rub_ngn(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.from_user.id != ADMIN_ID:
        await update.message.reply_text("Unauthorized access!")
        return

    global RUB_NGN_X, RUB_NGN_Y
    try:
        RUB_NGN_X = float(context.args[0])
        RUB_NGN_Y = float(context.args[1])
        await update.message.reply_text(f"RUB_NGN_X set to {RUB_NGN_X}, RUB_NGN_Y set to {RUB_NGN_Y}.")
    except (ValueError, IndexError):
        await update.message.reply_text("Usage: /setrubngn <X> <Y>")

# --- Unknown Command Handler ---
async def unknown(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("I didn't understand that command.")

def main():
    application = Application.builder().token(BOT_TOKEN).build()

    conv_handler = ConversationHandler(
        entry_points=[CommandHandler("start", start)],
        states={
            CURRENCY_SELECTION: [CallbackQueryHandler(currency_selection)],
            AMOUNT_INPUT: [MessageHandler(filters.TEXT & ~filters.COMMAND, amount_input)],
            CONFIRM_TRANSFER: [CallbackQueryHandler(confirm_transfer)],
            ACCOUNT_NUMBER_INPUT: [MessageHandler(filters.TEXT & ~filters.COMMAND, account_number_input)],
        },
        fallbacks=[CommandHandler("start", start)],
    )

    application.add_handler(conv_handler)
    application.add_handler(CommandHandler("setngnrub", set_ngn_rub))
    application.add_handler(CommandHandler("setrubngn", set_rub_ngn))
    application.add_handler(MessageHandler(filters.COMMAND, unknown))

    application.run_polling()

if __name__ == "__main__":
    main()