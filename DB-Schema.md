DB-Schema

<details>
<summary>DB-Schema</summary>


-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
-- -----------------------------------------------------
-- Schema comongDB
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema comongDB
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `comongDB` DEFAULT CHARACTER SET utf8 ;
USE `comongDB` ;

-- -----------------------------------------------------
-- Table `comongDB`.`category`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`category` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `pid` INT NULL DEFAULT NULL,
  `depth` INT NULL DEFAULT NULL,
  `category` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 19
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`chat`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`chat` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `text` VARCHAR(300) NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `room` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 362
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `nickname` VARCHAR(15) NULL DEFAULT NULL,
  `email` VARCHAR(45) NOT NULL,
  `mobile` VARCHAR(45) NULL DEFAULT NULL,
  `password` VARCHAR(300) NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `gender` VARCHAR(45) NULL DEFAULT NULL,
  `birthday` DATE NULL DEFAULT NULL,
  `role` VARCHAR(15) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 94
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`item`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `contents` LONGTEXT NULL DEFAULT NULL,
  `price` INT NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `image_src` VARCHAR(255) NULL DEFAULT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_post_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_post_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 104
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`chat_has_item`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`chat_has_item` (
  `chat_id` INT NOT NULL,
  `item_id` INT NOT NULL,
  PRIMARY KEY (`chat_id`, `item_id`),
  INDEX `fk_chat_has_item_item1_idx` (`item_id` ASC) VISIBLE,
  INDEX `fk_chat_has_item_chat1_idx` (`chat_id` ASC) VISIBLE,
  CONSTRAINT `fk_chat_has_item_chat1`
    FOREIGN KEY (`chat_id`)
    REFERENCES `comongDB`.`chat` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_chat_has_item_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`item_has_category`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_has_category` (
  `item_id` INT NOT NULL,
  `category_id` INT NOT NULL,
  PRIMARY KEY (`item_id`, `category_id`),
  INDEX `fk_item_has_category_category1_idx` (`category_id` ASC) VISIBLE,
  INDEX `fk_item_has_category_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_has_category_category1`
    FOREIGN KEY (`category_id`)
    REFERENCES `comongDB`.`category` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_item_has_category_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`refreshtoken`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`refreshtoken` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `refreshtoken` VARCHAR(500) NULL DEFAULT NULL,
  `exp` DATETIME NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT NULL,
  `updatedAt` DATETIME NULL DEFAULT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_refreshtoken_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_refreshtoken_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 225
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`item_inventory`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_inventory` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `item_id` INT NOT NULL,
  `stock` INT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_item_inventory_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_inventory_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`user_payment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_payment` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `payment_type` VARCHAR(45) NULL,
  `payment_status` VARCHAR(45) NULL,
  `expiry` DATETIME NULL,
  `detail` VARCHAR(225) NULL,
  `total_amount` VARCHAR(45) NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_user_payment_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_payment_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`user_address`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_address` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `address_line1` VARCHAR(45) NULL,
  `address_line2` VARCHAR(45) NULL,
  `city` VARCHAR(45) NULL,
  `postal_code` VARCHAR(45) NULL,
  `country` VARCHAR(45) NULL,
  `telephone` VARCHAR(45) NULL,
  `mobile` VARCHAR(45) NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_user_address_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_address_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`order`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `order_date` DATE NULL,
  `total_amount` INT NULL,
  `state` VARCHAR(45) NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`order_detail`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_detail` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `order_amount` INT NULL,
  `total_price` INT NULL,
  `state` VARCHAR(45) NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`order_detail_has_item`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_detail_has_item` (
  `order_detail_id` INT NOT NULL,
  `item_id` INT NOT NULL,
  PRIMARY KEY (`order_detail_id`, `item_id`),
  INDEX `fk_order_detail_has_item_item1_idx` (`item_id` ASC) VISIBLE,
  INDEX `fk_order_detail_has_item_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_detail_has_item_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_order_detail_has_item_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`order_detail_has_order`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_detail_has_order` (
  `order_detail_id` INT NOT NULL,
  `order_id` INT NOT NULL,
  PRIMARY KEY (`order_detail_id`, `order_id`),
  INDEX `fk_order_detail_has_order_order1_idx` (`order_id` ASC) VISIBLE,
  INDEX `fk_order_detail_has_order_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_detail_has_order_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_order_detail_has_order_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`order_has_user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_has_user` (
  `order_id` INT NOT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`order_id`, `user_id`),
  INDEX `fk_order_has_user_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_order_has_user_order1_idx` (`order_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_has_user_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_order_has_user_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`chat_has_user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`chat_has_user` (
  `chat_id` INT NOT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`chat_id`, `user_id`),
  INDEX `fk_chat_has_user_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_chat_has_user_chat1_idx` (`chat_id` ASC) VISIBLE,
  CONSTRAINT `fk_chat_has_user_chat1`
    FOREIGN KEY (`chat_id`)
    REFERENCES `comongDB`.`chat` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_chat_has_user_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`user_payment_has_order`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_payment_has_order` (
  `user_payment_id` INT NOT NULL,
  `order_id` INT NOT NULL,
  PRIMARY KEY (`user_payment_id`, `order_id`),
  INDEX `fk_user_payment_has_order_order1_idx` (`order_id` ASC) VISIBLE,
  INDEX `fk_user_payment_has_order_user_payment1_idx` (`user_payment_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_payment_has_order_user_payment1`
    FOREIGN KEY (`user_payment_id`)
    REFERENCES `comongDB`.`user_payment` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_user_payment_has_order_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`shopping_cart`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`shopping_cart` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_shopping_cart_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_shopping_cart_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`shipping`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`shipping` (
  `id` INT NOT NULL,
  `shipping_method` VARCHAR(45) NULL,
  `shipping_charge` INT NULL,
  `state` VARCHAR(45) NULL,
  `tracking_number` VARCHAR(45) NULL,
  `order_id` INT NOT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`, `order_id`),
  INDEX `fk_shipping_order1_idx` (`order_id` ASC) VISIBLE,
  CONSTRAINT `fk_shipping_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`user_payment_has_shipping`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_payment_has_shipping` (
  `user_payment_id` INT NOT NULL,
  `shipping_id` INT NOT NULL,
  `shipping_order_id` INT NOT NULL,
  PRIMARY KEY (`user_payment_id`, `shipping_id`, `shipping_order_id`),
  INDEX `fk_user_payment_has_shipping_shipping1_idx` (`shipping_id` ASC, `shipping_order_id` ASC) VISIBLE,
  INDEX `fk_user_payment_has_shipping_user_payment1_idx` (`user_payment_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_payment_has_shipping_user_payment1`
    FOREIGN KEY (`user_payment_id`)
    REFERENCES `comongDB`.`user_payment` (`id`)
    ON DELETE NO ACTION
    ON UPDATE CASCADE,
  CONSTRAINT `fk_user_payment_has_shipping_shipping1`
    FOREIGN KEY (`shipping_id` , `shipping_order_id`)
    REFERENCES `comongDB`.`shipping` (`id` , `order_id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`item_inventory_has_order_detail`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_inventory_has_order_detail` (
  `item_inventory_id` INT NOT NULL,
  `order_detail_id` INT NOT NULL,
  PRIMARY KEY (`item_inventory_id`, `order_detail_id`),
  INDEX `fk_item_inventory_has_order_detail_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  INDEX `fk_item_inventory_has_order_detail_item_inventory1_idx` (`item_inventory_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_inventory_has_order_detail_item_inventory1`
    FOREIGN KEY (`item_inventory_id`)
    REFERENCES `comongDB`.`item_inventory` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_item_inventory_has_order_detail_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`shopping_cart_has_order_detail`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`shopping_cart_has_order_detail` (
  `shopping_cart_id` INT NOT NULL,
  `order_detail_id` INT NOT NULL,
  PRIMARY KEY (`shopping_cart_id`, `order_detail_id`),
  INDEX `fk_shopping_cart_has_order_detail_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  INDEX `fk_shopping_cart_has_order_detail_shopping_cart1_idx` (`shopping_cart_id` ASC) VISIBLE,
  CONSTRAINT `fk_shopping_cart_has_order_detail_shopping_cart1`
    FOREIGN KEY (`shopping_cart_id`)
    REFERENCES `comongDB`.`shopping_cart` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_shopping_cart_has_order_detail_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`comment` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `contents` VARCHAR(300) NULL,
  `image_src` VARCHAR(255) NULL,
  `status` VARCHAR(45) NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`comment_has_user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`comment_has_user` (
  `comment_id` INT NOT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`comment_id`, `user_id`),
  INDEX `fk_comment_has_user_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_comment_has_user_comment1_idx` (`comment_id` ASC) VISIBLE,
  CONSTRAINT `fk_comment_has_user_comment1`
    FOREIGN KEY (`comment_id`)
    REFERENCES `comongDB`.`comment` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_has_user_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `comongDB`.`item_has_comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_has_comment` (
  `item_id` INT NOT NULL,
  `comment_id` INT NOT NULL,
  PRIMARY KEY (`item_id`, `comment_id`),
  INDEX `fk_item_has_comment_comment1_idx` (`comment_id` ASC) VISIBLE,
  INDEX `fk_item_has_comment_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_has_comment_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_item_has_comment_comment1`
    FOREIGN KEY (`comment_id`)
    REFERENCES `comongDB`.`comment` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;



</details>


![DB-Schema](https://imagedelivery.net/BOKuAiJyROlMLXwCcBYMqQ/0d7d36a0-49f5-4753-ed07-16373b66a100/pictures)