Laravel Factory

1 - php artisan make:factory BankFactory

2 - 
 <?php
namespace Database\Factories;
use App\Models\Goods;
use Illuminate\Database\Eloquent\Factories\Factory;
class GoodsFactory extends Factory
{
protected $model = Goods::class;
    public function definition()
    {
        return [
            'name'=> $this->faker->name()
            'company_name' => $faker->unique()->name,
        ];
    }
}
