# Brief documentation

### This project works by MVC structure for example <br>

`Model       -> View                -> Controller` <br>
`Product.php -> product.blade.index -> ProductsController.php` <br>

### **`Model`** is where you should define the `table` that is meant for this purpose for example <br>
```bash
protected $fillable = [
        'name', 'description', 'product_category_id', 'country',
        'price', 'stock', 'stock_defective', 'image','availability',
        'weight','product_code','usage',
    ];
```
### **`Controller`** where you should define the `actions` of your script which will take place by the user for example
```bash
 public function index()
    {
        $products = Product::paginate(25);

        return view('inventory.products.index', compact('products',$products));
    }

    public function create()
    {
        $categories = ProductCategory::all();
        return view('inventory.products.create', compact('categories'));
    }
```
### `Views` is used to interact with `controller` actions for `CRUD` <br>  `C -> create` <br> `R -> read` <br> `U -> update` <br> `D -> delete` <br>
for example <br>
```bash
@foreach ($products as $product)
    <tr>
        <td><a href="{{ route('categories.show', $product->category) }}">{{ $product->category->name }}</a></td>
        <td>{{ $product->name }}</td>
        <td>{{ format_money($product->price) }}</td>
        <td>{{ $product->stock }}</td>
        <td>{{ $product->stock_defective }}</td>
        <td>{{ $product->solds->sum('qty') }}</td>
        <td>{{ $product->country }}</td>
        <td>{{ format_weight($product->weight) }}</td>
        <td><img height="64px" width="64px" src="{{ url('public/images/products_images'.$product->image) }}" class="rounded-circle" alt="{{ asset('storage/images'.$product->image) }}" title="Product image"></td>
        <td class="td-actions text-right">
            <a href="{{ route('products.show', $product) }}" class="btn btn-link" data-toggle="tooltip" data-placement="bottom" title="{{__('translation.More_Details')}}">
                <i class="tim-icons icon-zoom-split"></i>
            </a>
            <a href="{{ route('products.edit', $product) }}" class="btn btn-link" data-toggle="tooltip" data-placement="bottom" title="{{__('translation.edit_product')}}">
                <i class="tim-icons icon-pencil"></i>
            </a>
            <form action="{{ route('products.destroy', $product) }}" method="post" class="d-inline">
                @csrf
                @method('delete')
                <button type="button" class="btn btn-link" data-toggle="tooltip" data-placement="bottom" title="{{__('translation.Delete_Product')}}"
                        onclick="confirm('{{__('translation.Are_you_sure_you_want_to_remove_this_product?')}}') ? this.parentElement.submit() : ''">
                    <i class="tim-icons icon-simple-remove"></i>
                </button>
            </form>
        </td>
    </tr>
@endforeach
```
### `routes` usually served in `web.php` you have to assign the routes there