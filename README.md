# Домашнее задание 2. Системы хранения и обработки данных

<!-- ## Headers -->
## Пролог
Работу выполнил: Игошин Дмитрий Владимирович. Все картинки находятся тут, в README.md. Код тоже

<!-- # This is a Heading h1 -->
## Описание
<!-- ###### This is a Heading h6 -->
Перед началом работы с данными, их нужно загрузить. Предварительно я создал структуру базы данных через сервис [dbdiagram.io](https://dbdiagram.io/).

![This is an alt text.](/image/db_schema.png "This is a sample image.")

Макет базы данных в Dbeaver создавал с помощью кода:
```
CREATE TABLE "customer" (
  "customer_id" integer PRIMARY KEY,
  "first_name" varchar NOT NULL,
  "last_name" varchar,
  "gender" varchar NOT NULL,
  "DOB" date,
  "job_title" varchar,
  "job_industry_category" varchar NOT NULL,
  "wealth_segment" varchar NOT NULL,
  "deceased_indicator" varchar NOT NULL,
  "owns_car" varchar NOT NULL,
  "address" varchar NOT NULL,
  "postcode" smallint NOT NULL,
  "state" varchar NOT NULL,
  "country" varchar NOT NULL,
  "property_valuation" smallint NOT NULL
);

CREATE TABLE "product" (
  "product_id" integer PRIMARY KEY,
  "brand" varchar,
  "product_line" varchar,
  "product_class" varchar,
  "product_size" varchar,
  "list_price" float4 NOT NULL,
  "standard_cost" float4
);

CREATE TABLE "orders" (
  "order_id" integer PRIMARY KEY,
  "customer_id" integer NOT NULL,
  "order_date" date NOT NULL,
  "online_order" bool,
  "order_status" varchar NOT NULL
);

CREATE TABLE "order_items" (
  "order_item_id" integer PRIMARY KEY,
  "order_id" integer NOT NULL,
  "product_id" integer NOT NULL,
  "quantity" float4 NOT NULL,
  "item_list_price_at_sale" float4 NOT NULL,
  "item_standard_cost_at_sale" float4
);
```
Значения ключей между таблицами не связывал.

Так как табличка product содержала неоднозначные соответсвия между product_id и всем остальным, было решено использовать немного модифицированные данные (не без помощи преподавателя). С помощью SQL запроса были взяты только те строки, у которых впервые упоминается product_id. Результат записал в таблицу prooduct_cor
```
create table product_cor as
 select *
 from (
  select *
   ,row_number() over(partition by product_id order by list_price desc) as rn
  from product)
 where rn = 1
```
Скриншоты успешного создания баз данных:

![This is an alt text.](/image/success_bd_create_1.png "This is a sample image.")
![This is an alt text.](/image/success_bd_create_2.png "This is a sample image.")
![This is an alt text.](/image/success_bd_create_3.png "This is a sample image.")
![This is an alt text.](/image/success_bd_create_4.png "This is a sample image.")
![This is an alt text.](/image/success_bd_create_5.png "This is a sample image.")

Для форматирования кода использовал комбинацию ```CTRL + Shift + F``` в Dbeaver

## Задачи
### Задача 1. 
Вывести все уникальные бренды, у которых есть хотя бы один продукт со стандартной стоимостью выше 1500 долларов, и суммарными продажами не менее 1000 единиц.
```
select
	distinct brand
from
	product_cor
left join order_items on
	product_cor.product_id = order_items.product_id
group by
	brand,
	standard_cost
having
	(max(standard_cost) > 1500)
	and sum(quantity) > 1000
```

![This is an alt text.](/image/ex1.png "This is a sample image.")

### Задача 2. 
Для каждого дня в диапазоне с 2017-04-01 по 2017-04-09 включительно вывести количество подтвержденных онлайн-заказов и количество уникальных клиентов, совершивших эти заказы.
```
with count_ord as (
select
	order_date,
	count(order_status) count_ord
from
	orders
where
	(order_date between '2017-04-01' and '2017-04-09')
	and order_status = 'Approved'
group by
	order_date
order by
	order_date),
	count_customers as (
select
	order_date, 
	count(distinct customer_id) count_cust
from
	orders
where
	(order_date between '2017-04-01' and '2017-04-09')
		and order_status = 'Approved'
	group by
		order_date
	order by
		order_date
	)
select
	cc.order_date,
	count_ord,
	count_cust
from
	count_customers cc
join count_ord co on
	co.order_date = cc.order_date
```

![This is an alt text.](/image/ex2.png "This is a sample image.")

### Задача 3. 
Вывести профессии клиентов:
* из сферы IT, чья профессия начинается с Senior;
* из сферы Financial Services, чья профессия начинается с Lead.

Для обеих групп учитывать только клиентов старше 35 лет. Объединить выборки с помощью UNION ALL.
```
(
select
	job_title
from
	customer
where
	((job_title ilike 'senior%')
		and job_industry_category = 'IT'
		and (extract(year from age(current_date, "DOB"))>35)) 
) 
union all
(
select
	job_title
from
	customer
where
	(job_industry_category = 'Financial Services'
		and (job_title ilike 'lead%')
			and (extract(year from age(current_date, "DOB"))>35))
)			
```

Вторая таблица не имеет подходящих должностей, поэтому весь этот сложный запрос эквивалентен результату вывода первой таблицы

![This is an alt text.](/image/ex3.png "This is a sample image.")


### Задача 4. 
Вывести бренды, которые были куплены клиентами из сферы Financial Services, но не были куплены клиентами из сферы IT.
```
select
	distinct brand
from
	product_cor
left join order_items on
	product_cor.product_id = order_items.product_id
left join orders on
	order_items.order_item_id = orders.order_id
left join customer on
	orders.customer_id = customer.customer_id
where
	job_industry_category = 'Financial Services'
	and brand not in (
	select
		distinct brand
	from
		product_cor
	left join order_items on
		product_cor.product_id = order_items.product_id
	left join orders on
		order_items.order_item_id = orders.order_id
	left join customer on
		orders.customer_id = customer.customer_id
	where
		job_industry_category = 'IT')
```

Вывод пустой, потому что таких товаров нет

![This is an alt text.](/image/ex4.png "This is a sample image.")

### Задача 5. 
Вывести 10 клиентов (ID, имя, фамилия), которые совершили наибольшее количество онлайн-заказов (в штуках) брендов Giant Bicycles, Norco Bicycles, Trek Bicycles, при условии, что они активны и имеют оценку имущества (property_valuation) выше среднего среди клиентов из того же штата.
```
with avg_prop_valuation as (
select
	state,
	AVG(property_valuation) as avg_prop_val
from
	customer
group by
	state
), 
filtered_customers as (
select
	c.customer_id,
	c.first_name,
	c.last_name
from
	customer c
join 
        avg_prop_valuation apv on
	c.state = apv.state
where
	c.deceased_indicator = 'N'
	and c.property_valuation > apv.avg_prop_val
),
customer_order_quantities as (
select
	fc.customer_id,
	Count(oi.quantity) as total_quantity
from
	filtered_customers fc
join 
        orders o on
	fc.customer_id = o.customer_id
join 
        order_items oi on
	o.order_id = oi.order_item_id
join 
        product_cor pc on
	oi.product_id = pc.product_id
where
	o.online_order = 'True'
	and pc.brand in ('Giant Bicycles', 'Norco Bicycles', 'Trek Bicycles')
group by
	fc.customer_id
)
select
	fc.customer_id,
	fc.first_name,
	fc.last_name,
	coq.total_quantity
from
	filtered_customers fc
join 
    customer_order_quantities coq on
	fc.customer_id = coq.customer_id
order by
	coq.total_quantity desc
limit 10
```

![This is an alt text.](/image/ex5.png "This is a sample image.")

### Задача 6. 
Вывести всех клиентов (ID, имя, фамилия), у которых нет подтвержденных онлайн-заказов за последний год, но при этом они владеют автомобилем и их сегмент благосостояния не Mass Customer.
```
select
	distinct c.customer_id,
	c.first_name,
	c.last_name
from
	customer c
join orders o on
	o.customer_id = c.customer_id
where
	(c.owns_car = 'Yes')
	and 
	(c.wealth_segment <> 'Mass Customer')
	and 
	(((o.online_order = 'True'
		and o.order_status <> 'Approved')
	or (o.online_order <> 'True'))
		and
	o.order_date between '2017-01-01' and '2018-01-01')
order by
	c.customer_id
```

Считалось, что фраза "нет подтвержденных онлайн заказов" не исключает возможность наличия оффлайн-заказов. Также считалось, что "за последний год" = "за 2017 год" постольку поскольку в БД нет дат, больших 30 декабря 2017

![This is an alt text.](/image/ex6_1.png "This is a sample image.")
![This is an alt text.](/image/ex6_2.png "This is a sample image.")

### Задача 7. 
Вывести всех клиентов из сферы 'IT' (ID, имя, фамилия), которые купили 2 из 5 продуктов с самой высокой list_price в продуктовой линейке Road.
```
select
	c.customer_id,
	first_name,
	last_name
from
	customer c
join orders o on
	c.customer_id = o.customer_id
join order_items oi on
	oi.order_item_id = o.order_id
join product_cor pc on
	pc.product_id = oi.product_id
where
	c.job_industry_category = 'IT'
	and pc.product_id in (
	select
		product_id
	from
		product_cor
	where
		product_line = 'Road'
	order by
		list_price desc
	limit 5)
group by
	c.customer_id,
	c.first_name,
	c.last_name
having
	count(distinct pc.product_id) >= 2
```

![This is an alt text.](/image/ex7.png "This is a sample image.")

### Задача 8. 
Вывести клиентов (ID, имя, фамилия, сфера деятельности) из сфер IT или Health, которые совершили не менее 3 подтвержденных заказов в период 2017-01-01 по 2017-03-01, и при этом их общий доход от этих заказов превышает 10 000 долларов.
Разделить вывод на две группы (IT и Health) с помощью UNION.
```
(
select
	c.customer_id as ID,
	c.first_name,
	c.last_name,
	c.job_industry_category
from
	customer as c
join
        orders as o on
	c.customer_id = o.customer_id
join
        order_items as oi on
	o.order_id = oi.order_id
join
        product_cor as pc on
	oi.product_id = pc.product_id
where
	c.job_industry_category = 'IT'
	and o.order_status = 'Approved'
	and o.order_date between '2017-01-01' and '2017-03-01'
group by
	c.customer_id,
	c.first_name,
	c.last_name,
	c.job_industry_category
having
	Count(distinct o.order_id) >= 3
	and sum(oi.quantity * pc.list_price) > 10000
)
union
(
select
        c.customer_id as ID,
        c.first_name,
        c.last_name,
        c.job_industry_category
from
        customer as c
join
        orders as o on
c.customer_id = o.customer_id
join
        order_items as oi on
o.order_id = oi.order_id
join
        product_cor as pc on
oi.product_id = pc.product_id
where
        c.job_industry_category = 'Health'
and o.order_status = 'Approved'
and o.order_date between '2017-01-01' and '2017-03-01'
group by
        c.customer_id,
c.first_name,
c.last_name,
c.job_industry_category
having
        count(distinct o.order_id) >= 3
	and sum(oi.quantity * pc.list_price) > 10000
)
order by
    job_industry_category
```

![This is an alt text.](/image/ex8_1.png "This is a sample image.")
![This is an alt text.](/image/ex8_2.png "This is a sample image.")
