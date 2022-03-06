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
-- Table `comongDB`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL DEFAULT NULL,
  `storename` VARCHAR(15) NULL DEFAULT NULL,
  `email` VARCHAR(45) NOT NULL,
  `mobile` VARCHAR(45) NULL DEFAULT NULL,
  `password` VARCHAR(300) NULL DEFAULT NULL,
  `gender` SMALLINT NULL DEFAULT NULL,
  `birthday` DATE NULL DEFAULT NULL,
  `role` SMALLINT NOT NULL DEFAULT '0',
  `myimg_src` VARCHAR(100) NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 298
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`item`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) CHARACTER SET 'utf8mb4' NULL DEFAULT NULL,
  `contents` LONGTEXT CHARACTER SET 'utf8mb4' NULL DEFAULT NULL,
  `price` INT NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `image_src` LONGTEXT NULL DEFAULT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_post_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_post_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 3444
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`bookmark`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`bookmark` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `item_id` INT NOT NULL,
  `ismarked` TINYINT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  INDEX `fk_bookmark_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_bookmark_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_bookmark_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_bookmark_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 67
DEFAULT CHARACTER SET = utf8;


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
-- Table `comongDB`.`category_has_user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`category_has_user` (
  `category_id` INT NOT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`category_id`, `user_id`),
  INDEX `fk_category_has_user_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_category_has_user_category1_idx` (`category_id` ASC) VISIBLE,
  CONSTRAINT `fk_category_has_user_category1`
    FOREIGN KEY (`category_id`)
    REFERENCES `comongDB`.`category` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_category_has_user_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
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
-- Table `comongDB`.`item_inventory`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_inventory` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `item_id` INT NOT NULL,
  `stock` INT NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_item_inventory_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_inventory_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 3101
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`order_detail`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_detail` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `order_amount` INT NULL DEFAULT NULL,
  `peritem_price` INT NULL DEFAULT NULL,
  `status` VARCHAR(45) NULL DEFAULT NULL,
  `user_id` INT NOT NULL,
  `item_id` INT NOT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_order_detail_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_order_detail_item1_idx` (`item_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_detail_item1`
    FOREIGN KEY (`item_id`)
    REFERENCES `comongDB`.`item` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_order_detail_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 12008
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`item_review`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`item_review` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `contents` VARCHAR(300) NULL DEFAULT NULL,
  `image_src` LONGTEXT NULL DEFAULT NULL,
  `score` SMALLINT NULL DEFAULT '0',
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `user_id` INT NOT NULL,
  `order_detail_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_item_review_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_item_review_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  CONSTRAINT `fk_item_review_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`),
  CONSTRAINT `fk_item_review_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 8514
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`keyword`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`keyword` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `keyword` VARCHAR(45) NULL DEFAULT NULL,
  `score` INT NULL DEFAULT NULL,
  `user_id` INT NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  INDEX `fk_keyword_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_keyword_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 7355
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`notification`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`notification` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NULL DEFAULT NULL,
  `contents` LONGTEXT CHARACTER SET 'utf8mb4' NULL DEFAULT NULL,
  `read` TINYINT NULL DEFAULT '0',
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_notification_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_notification_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 148
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`order`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order` (
  `id` VARCHAR(45) NOT NULL,
  `total_amount` INT NULL DEFAULT NULL,
  `status` VARCHAR(45) NULL DEFAULT NULL,
  `user_id` INT NOT NULL,
  `shipping_status` VARCHAR(45) NULL DEFAULT NULL,
  `shipping_company` VARCHAR(45) NULL DEFAULT NULL,
  `shipping_code` VARCHAR(100) NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `address_line1` VARCHAR(45) NULL DEFAULT NULL,
  `address_line2` VARCHAR(45) NULL DEFAULT NULL,
  `postal_code` VARCHAR(45) NULL DEFAULT NULL,
  `email` VARCHAR(45) NULL DEFAULT NULL,
  `contact` VARCHAR(45) NULL DEFAULT NULL,
  `buyer_name` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_order_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`order_detail_has_order`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`order_detail_has_order` (
  `order_detail_id` INT NOT NULL,
  `order_id` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`order_id`, `order_detail_id`),
  INDEX `fk_order_detail_has_order_order1_idx` (`order_id` ASC) VISIBLE,
  INDEX `fk_order_detail_has_order_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  CONSTRAINT `fk_order_detail_has_order_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_order_detail_has_order_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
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
AUTO_INCREMENT = 228
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`replace_refund`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`replace_refund` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NULL DEFAULT NULL,
  `contents` VARCHAR(300) NULL DEFAULT NULL,
  `image_src` LONGTEXT NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `order_detail_id` INT NOT NULL,
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_replaceandrefund_order_detail1_idx` (`order_detail_id` ASC) VISIBLE,
  INDEX `fk_replaceandrefund_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_replaceandrefund_order_detail1`
    FOREIGN KEY (`order_detail_id`)
    REFERENCES `comongDB`.`order_detail` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_replaceandrefund_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`user_address`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_address` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `address_line1` VARCHAR(45) NULL DEFAULT NULL,
  `address_line2` VARCHAR(45) NULL DEFAULT NULL,
  `city` VARCHAR(45) NULL DEFAULT NULL,
  `postal_code` VARCHAR(45) NULL DEFAULT NULL,
  `country` VARCHAR(45) NULL DEFAULT NULL,
  `telephone` VARCHAR(45) NULL DEFAULT NULL,
  `mobile` VARCHAR(45) NULL DEFAULT NULL,
  `email` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_user_address_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_address_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 51
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`user_payment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`user_payment` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `order_id` VARCHAR(45) NOT NULL,
  `payment_method` VARCHAR(45) NULL DEFAULT NULL,
  `detail` VARCHAR(225) NULL DEFAULT NULL,
  `total_amount` VARCHAR(45) NULL DEFAULT NULL,
  `imp_uid` VARCHAR(45) NULL DEFAULT NULL,
  `merchant_uid` VARCHAR(45) NULL DEFAULT NULL,
  `buyer_name` VARCHAR(45) NULL DEFAULT NULL,
  `status` VARCHAR(45) NULL DEFAULT NULL,
  `createdAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedAt` DATETIME NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `address_line1` VARCHAR(45) NULL DEFAULT NULL,
  `address_line2` VARCHAR(45) NULL DEFAULT NULL,
  `postal_code` VARCHAR(45) NULL DEFAULT NULL,
  `email` VARCHAR(45) NULL DEFAULT NULL,
  `contact` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_user_payment_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_user_payment_order1_idx` (`order_id` ASC) VISIBLE,
  CONSTRAINT `fk_user_payment_order1`
    FOREIGN KEY (`order_id`)
    REFERENCES `comongDB`.`order` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_user_payment_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 125
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;




</details>


![DB-Schema](https://imagedelivery.net/BOKuAiJyROlMLXwCcBYMqQ/0dfd1149-efcb-46ab-0f95-9a380fcbbf00/public)