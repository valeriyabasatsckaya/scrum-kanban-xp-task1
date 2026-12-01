# TDD и рефакторинг на карточке F-02a (задача 2)

**Студент:** Басацкая В. | Карточка: «Корзина: добавить/удалить, пересчёт суммы» (5 SP), исполнитель Мария, ревью Илья/Ольга.

## 1. Red — тест до кода

```ts
// tests/cart.spec.ts
it('2 кг яблок по 120 ₽ со скидкой 10% дают 216 ₽', () => {
  const cart = new Cart();
  cart.add({ sku: 'APPLE-1KG', priceKopecks: 12000, qty: 2, discount: 0.1 });
  expect(cart.totalKopecks()).toBe(21600); // все деньги в копейках
});

it('удаление последнего товара обнуляет сумму', () => {
  const cart = new Cart();
  cart.add({ sku: 'MILK-1L', priceKopecks: 9500, qty: 1, discount: 0 });
  cart.remove('MILK-1L');
  expect(cart.totalKopecks()).toBe(0);
});
```

Прогон: `npm test` → **RED** (`totalKopecks()` ещё не реализован / возвращает 0).

## 2. Green — минимальный код

```ts
class Cart {
  private lines: Line[] = [];
  add(line: Line) { this.lines.push(line); }
  remove(sku: string) { this.lines = this.lines.filter(l => l.sku !== sku); }
  totalKopecks(): number {
    return this.lines.reduce((sum, l) =>
      sum + Math.round(l.priceKopecks * l.qty * (1 - l.discount)), 0);
  }
}
```

Прогон: **GREEN**. Никаких других изменений в этом коммите.

## 3. Refactor — деньги в отдельное значение

Сумма в `number` с плавающей точкой давала «215.999999 ₽» на витрине. Вынесли `Money` (целые копейки) и округление в одном месте:

```ts
const total = Money.fromKopecks(
  lines.reduce((s, l) => s + l.price.times(l.qty).minus(l.discount).kopecks, 0)
);
expect(total.format()).toBe('216.00 ₽');
```

Тесты остаются зелёными; рефакторинг — отдельный коммит без новых фич.

## 4. Acceptance и CI

- Acceptance-тест Ольги: «добавить → изменить количество → удалить → сумма 0» — через UI staging.
- CI (T-01): на каждый PR `lint → unit → acceptance → smoke → deploy staging`; зелёный CI — обязательное условие ревью (DoD).

## 5. Collective Code Ownership в этом же модуле

Мария отсутствовала 3-й день спринта, поэтому правку валидации количества в её файле вносили Ольга и Даниил через PR #43; Илья обновил тест телеметрии в том же модуле. Ревью обязательно от второго человека — автор кода не ревьюит себя.

## Зачем и какой эффект

| Вопрос | Ответ |
|---|---|
| Зачем TDD | Скидки и цены у каждого фермера свои; ошибка округления сразу бьёт по заказу |
| Эффект | 0 регрессий по сумме за спринт, ~3 ч сэкономлено QA на ручном пересчёте |
| Риск без него | Hotfix «итог отличается на 1 ₽» на 8-й день, сорванный residual buffer |
| Зачем Refactoring | В `PricingService` было 4 копии правил скидок для витрины, корзины и заказа |
| Эффект | Новая скидка за самовывоз добавляется одним классом `DiscountPolicy` + одним тестом |
| Риск без него | Рассинхрон цены на витрине и в чеке, замеченный только на Review |
