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
-- Table `comongDB`.`categories`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`categories` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `pid` INT NULL,
  `depth` INT NULL,
  `category` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 8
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
  `address01` VARCHAR(100) NULL DEFAULT NULL,
  `address02` VARCHAR(45) NULL DEFAULT NULL,
  `gender` VARCHAR(45) NULL,
  `birthday` DATE NULL,
  `role` VARCHAR(15) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 88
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
  `user_id` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_chat_user1_idx` (`user_id` ASC) VISIBLE,
  CONSTRAINT `fk_chat_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `comongDB`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 362
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`post`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`post` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `contents` VARCHAR(255) NULL DEFAULT NULL,
  `price` VARCHAR(45) NULL DEFAULT NULL,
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
-- Table `comongDB`.`post_has_categories`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`post_has_categories` (
  `post_id` INT NOT NULL,
  `categories_id` INT NOT NULL,
  PRIMARY KEY (`post_id`, `categories_id`),
  INDEX `fk_post_has_categories_categories1_idx` (`categories_id` ASC) VISIBLE,
  INDEX `fk_post_has_categories_post1_idx` (`post_id` ASC) VISIBLE,
  CONSTRAINT `fk_post_has_categories_categories1`
    FOREIGN KEY (`categories_id`)
    REFERENCES `comongDB`.`categories` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `postid`
    FOREIGN KEY (`post_id`)
    REFERENCES `comongDB`.`post` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `comongDB`.`post_has_chat`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `comongDB`.`post_has_chat` (
  `post_id` INT NOT NULL,
  `chat_id` INT NOT NULL,
  PRIMARY KEY (`post_id`, `chat_id`),
  INDEX `fk_post_has_chat_chat1_idx` (`chat_id` ASC) VISIBLE,
  INDEX `fk_post_has_chat_post1_idx` (`post_id` ASC) VISIBLE,
  CONSTRAINT `fk_post_has_chat_chat1`
    FOREIGN KEY (`chat_id`)
    REFERENCES `comongDB`.`chat` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_post_has_chat_post1`
    FOREIGN KEY (`post_id`)
    REFERENCES `comongDB`.`post` (`id`)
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
AUTO_INCREMENT = 218
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;







</details>


![DB-Schema](https://imagedelivery.net/BOKuAiJyROlMLXwCcBYMqQ/21a58768-4b57-41e8-21e6-3db0523d5d00/public)