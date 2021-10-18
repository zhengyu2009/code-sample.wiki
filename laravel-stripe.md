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



