### Initiate payment process
``` kotlin

@Handler
@Component
class PayPlanHandler {

    data class PaymentPlan(val description: String, val price: Int, val currency: String)

    val availablePlans = mapOf(
        1 to PaymentPlan("lowCostPlan", 100, "USD"),
        2 to PaymentPlan("highCostPlan", 10000, "USD")
    )

    @HandleText("my subscriptions")
    fun initiatePayment() = sendTelegramMessage {
        text = "Look at our plans!"
        inlineKeyboard {
            availablePlans.forEach {
                +row {
                    +button {
                        text = it.value.description
                        callbackData = "/checkoutPlan#" + it.key
                    }
                }
            }
        }
    }
}

```

### Add checkout command handler

``` kotlin
@HandleCommand("/checkoutPlan#")
fun checkoutPlan(@CommandParameter("checkoutPlan") planId: Int, update: Update) = sendTelegramInvoice {
    title = "Purchase plan"
    description = "Purchase description"
    paymentIdentifier = "checkout_plan_payment"
    currency = "USD"
    providerToken = "12312312123:TEST:abcdefg-08f8-4c0c-82a5-5435c797ac50"

    prices {
        +price {
           label = availablePlans[planId]?.description!!
           amount = availablePlans[planId]?.price!!
        }
    }
}
```

### Add pre checkout handler

``` kotlin

@TelegramHandlePreCheckout("checkout_plan_payment")
fun handlerPreCheckout(update: Update) = answerPreCheckout {
   preCheckoutQueryId = update.preCheckoutQuery.id
   ok = true
}

```

### Add success payment callback handler

``` kotlin
@TelegramHandleSuccessPayment("checkout_plan_payment")
fun successPaymentCallbackHandler(update: Update) {
   println("Success payment callback ${update.message.successfulPayment}")
}
```