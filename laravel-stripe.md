## User Model
```
App\Models\User

use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```
## Stripe Customer
```
use Laravel\Cashier\Cashier;

$user = Cashier::findBillable($stripeId);

$stripeCustomer = $user->createAsStripeCustomer();
$stripeCustomer = $user->createAsStripeCustomer($options);

return the Stripe customer object for a billable model:
$stripeCustomer = $user->asStripeCustomer();
$stripeCustomer = $user->createOrGetStripeCustomer();

$stripeCustomer = $user->updateStripeCustomer($options);
```
## Syncing Customer Data With Stripe
Typically, when your application's users update their name, email address, or other information that is also stored by Stripe,
you should inform Stripe of the updates. To automate this, you may define an event listener on your billable model that reacts
to the model's updated event. 
```
$customer->syncStripeCustomerDetails();
```
## Blance
```
$balance = $user->balance();
$user->applyBalance(-500, 'Premium customer top-up.');
$user->applyBalance(300, 'Bad usage penalty.');

// Retrieve all transactions...
$transactions = $user->balanceTransactions();

foreach ($transactions as $transaction) {
    // Transaction amount...
    $amount = $transaction->amount(); // $2.31

    // Retrieve the related invoice when available...
    $invoice = $transaction->invoice();
}
```
## Payment Methods
Due to Stripe limitations, you may not use the stored default payment method of a customer for single charges.
You must allow the customer to enter their payment method details using the Stripe.js library.
```
$user->addPaymentMethod($paymentMethod);
$paymentMethods = $user->paymentMethods();
$paymentMethod = $user->defaultPaymentMethod();
$paymentMethod = $user->findPaymentMethod($paymentMethodId);

if ($user->hasDefaultPaymentMethod()) {
    //
}
if ($user->hasPaymentMethod()) {
    //
}

// accepts a Stripe payment method identifier
$user->updateDefaultPaymentMethod($paymentMethod);
// The default payment method on a customer can only be used for invoicing and creating new subscriptions.
// Due to limitations imposed by Stripe, it may not be used for single charges.

// To sync your default payment method information with the customer's default payment method information in Stripe
$user->updateDefaultPaymentMethodFromStripe();

$paymentMethod->delete();
$user->deletePaymentMethods();
```
## Single Charges
```
Route::post('/purchase', function (Request $request) {
    $stripeCharge = $request->user()->charge(
        100, $request->paymentMethodId
    );

    // ...
});
```
## Stripe SDK
Many of Cashier's objects are wrappers around Stripe SDK objects.
If you would like to interact with the Stripe objects directly, 
you may conveniently retrieve them using the asStripe method:



