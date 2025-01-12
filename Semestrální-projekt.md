1. Vytvoření aplikace a příprava pro viewBinding
> buildFeatures
>         viewBinding = true
>     }
> private lateinit var binding: ActivityMainBinding
> binding = ActivityMainBinding.inflate(layoutInflater)
> setContentView(binding.root)