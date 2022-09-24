* 등급 테이블
```
CREATE TABLE `yummy-delivery`.`grade` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `count` INT NOT NULL,
  `grade` VARCHAR(15) NOT NULL,
  PRIMARY KEY (`id`))  
```
* 사용자 테이블
```
CREATE TABLE `yummy-delivery`.`user` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(40) NOT NULL,
  `password` VARCHAR(100) NOT NULL,
  `name` VARCHAR(40) NOT NULL,
  `phone` VARCHAR(40) NOT NULL,
  `address` VARCHAR(255) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `grade_id` INT NOT NULL,
  PRIMARY KEY (`id`, `grade_id`),
  INDEX `fk_user_grade1_idx` (`grade_id` ASC) VISIBLE,
    FOREIGN KEY (`grade_id`)
    REFERENCES `yummy-delivery`.`grade` (`id`)
```
* 판매자 테이블
```
CREATE TABLE `yummy-delivery`.`seller` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(40) NOT NULL,
  `password` VARCHAR(100) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `phone` VARCHAR(45) NOT NULL,
  `name` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
```
* 가게 테이블
```
CREATE TABLE `yummy-delivery`.`store` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(40) NOT NULL,
  `phone` VARCHAR(40) NOT NULL,
  `address` VARCHAR(255) NOT NULL,
  `category` VARCHAR(15) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `seller_id` INT NOT NULL,
  PRIMARY KEY (`id`, `seller_id`),
  INDEX `fk_store_seller1_idx` (`seller_id` ASC) VISIBLE,
    FOREIGN KEY (`seller_id`)
    REFERENCES `yummy-delivery`.`seller` (`id`)
```
* 주문 테이블
```
CREATE TABLE `yummy-delivery`.`order` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `pay_type` VARCHAR(40) NOT NULL,
  `total_price` INT NOT NULL,
  `address` VARCHAR(255) NOT NULL,
  `created_at` DATETIME NOT NULL,
  `user_id` INT NOT NULL,
  `user_grade_id` INT NOT NULL,
  `store_id` INT NOT NULL,
  `store_seller_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_order_user_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_order_store1_idx` (`store_id` ASC) VISIBLE,
    FOREIGN KEY (`user_id`)
    REFERENCES `yummy-delivery`.`user` (`id`)
    FOREIGN KEY (`store_id`)
    REFERENCES `yummy-delivery`.`store` (`id`)
```
* 주문 상태 테이블
```
CREATE TABLE `yummy-delivery`.`order_status` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `status` VARCHAR(40) NOT NULL,
  `updated_at` DATETIME NOT NULL,
  `order_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_order_status_order1_idx` (`order_id` ASC) VISIBLE,
    FOREIGN KEY (`order_id`)
    REFERENCES `yummy-delivery`.`order` (`id`)
```
* 메뉴 테이블
```
CREATE TABLE `yummy-delivery`.`menu` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(40) NOT NULL,
  `price` INT NOT NULL,
  `photo` TEXT NULL,
  `description` VARCHAR(255) NULL,
  `created_at` DATETIME NULL,
  `updated_at` DATETIME NULL,
  `store_id` INT NOT NULL,
  `store_seller_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_menu_store1_idx` (`store_id` ASC) VISIBLE,
    FOREIGN KEY (`store_id`)
    REFERENCES `yummy-delivery`.`store` (`id`)
```
* 주문 메뉴 테이블
```
CREATE TABLE `yummy-delivery`.`order_menu` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `menu_id` INT NOT NULL,
  `order_id` INT NOT NULL,
  PRIMARY KEY (`id`, `menu_id`, `order_id`),
  INDEX `fk_order_menu_menu1_idx` (`menu_id` ASC) VISIBLE,
  INDEX `fk_order_menu_order1_idx` (`order_id` ASC) VISIBLE,
    FOREIGN KEY (`menu_id`)
    REFERENCES `yummy-delivery`.`menu` (`id`)
    FOREIGN KEY (`order_id`)
    REFERENCES `yummy-delivery`.`order` (`id`)
```