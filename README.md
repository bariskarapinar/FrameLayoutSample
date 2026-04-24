# FrameLayout Sample Project

This project is a simple educational application designed to demonstrate the fundamentals of **FrameLayout** in Android development.

## What is FrameLayout?

`FrameLayout` is one of the simplest layout managers in Android. It is designed to block out an area on the screen to display a single item. Generally, `FrameLayout` should be used to hold a single child view, because it can be difficult to organize child views in a way that's scalable to different screen sizes without the children overlapping each other.

However, you can add multiple children to a `FrameLayout` and control their position using the `android:layout_gravity` attribute. In this case, views are drawn in a stack: the most recently added child is drawn on top.

### Key Characteristics:
- **Stacking Behavior**: Children are layered on top of each other.
- **Gravity Control**: Use `layout_gravity` to position children within the frame (e.g., `top`, `bottom`, `left`, `right`, `center`).
- **Performance**: Very lightweight compared to `ConstraintLayout` or `RelativeLayout`.

---

## Use Case: Profile Image with Edit Icon

In this sample, we use `FrameLayout` to overlay an "Add/Edit" icon on top of a base `ImageView`. This is a classic UI pattern for profile pictures or media selectors.

### 1. XML Layout Implementation

The `FrameLayout` contains two `ImageView` children. The first one is the large background image, and the second one is the small icon positioned at the bottom-right.

```xml
<FrameLayout
    android:id="@+id/fl_select_image"
    android:layout_width="match_parent"
    android:layout_height="250dp"
    app:layout_constraintTop_toTopOf="parent">

    <!-- Base Image (Bottom Layer) -->
    <ImageView
        android:id="@+id/iv_image"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="#E1E1E1"
        android:scaleType="fitXY" />

    <!-- Edit Icon (Top Layer) -->
    <ImageView
        android:id="@+id/iv_add_edit_image"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="end|bottom"
        android:padding="16dp"
        android:src="@drawable/ic_add_a_photo" />
</FrameLayout>
```

**Explanation:**
- `android:layout_gravity="end|bottom"`: This tells the second `ImageView` to align itself to the bottom-right corner of the `FrameLayout`.
- Since the icon is defined *after* the base image in the XML, it is rendered *on top*.

---

## 2. Kotlin Logic (Toggle Example)

In `MainActivity.kt`, we handle the click event on the icon to toggle between "Add" and "Edit" states.

```kotlin
val addEditImage = findViewById<ImageView>(R.id.iv_add_edit_image)
var isAddState = true

addEditImage.setOnClickListener {
    if (isAddState) {
        // Change to Edit icon
        addEditImage.setImageDrawable(
            ContextCompat.getDrawable(this, R.drawable.ic_vector_edit)
        )
    } else {
        // Change back to Add icon
        addEditImage.setImageDrawable(
            ContextCompat.getDrawable(this, R.drawable.ic_add_a_photo)
        )
    }
    isAddState = !isAddState
}
```

---

## Screenshots

Below is the visual representation of the layout:

| Initial State (Add) | Toggled State (Edit) |
|:---:|:---:|
| ![Initial Screenshot](screenshots/initial.png) | ![Edit Screenshot](screenshots/edit.png) |

---

## Interactive Demo (GIF)

![FrameLayout Demo](https://raw.githubusercontent.com/username/repo/main/screenshots/demo.gif)

## Summary for Beginners
- Use `FrameLayout` when you need to **stack** views.
- Use `android:layout_gravity` to move children around inside the frame.
- The order of elements in XML determines the **Z-order** (later elements are on top).
