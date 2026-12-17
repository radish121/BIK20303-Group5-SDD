// inventory management module

START

DISPLAY inventory list

WHEN user clicks "Adjust" on a product
    GET product details
    DISPLAY Adjust Stock modal (name, code, category, current stock)
    
    INPUT adjustment type
    INPUT quantity

    IF user clicks "Cancel" THEN
        CLOSE modal
    ELSE IF user clicks "Save Adjustment" THEN
        IF quantity <= 0 THEN
            DISPLAY error message
        ELSE
            new stock = current stock + quantity
            UPDATE product stock in database

            IF new stock <= minimum stock THEN
                status = "Low Stock"
            ELSE
                status = "In Stock"
            END IF

            CLOSE modal
            DISPLAY updated inventory list
        END IF
    END IF

END WHEN

STOP
